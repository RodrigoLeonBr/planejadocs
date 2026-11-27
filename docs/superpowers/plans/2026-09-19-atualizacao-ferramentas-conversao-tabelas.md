# Modernização e Higienização do Pipeline de Tabelas Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Modernizar o pipeline de extração de tabelas do PlanejaDocs tornando o motor PyMuPDF o padrão de alta performance, adicionando higienização financeira/numérica (2 casas decimais), consolidação multi-páginas e suporte a exportação pronta para bancos de dados (SQL) e Excel Brasil.

**Architecture:** O pipeline substitui a dependência primária do `pdfplumber` por `pymupdf` (`table.extract()`), que executa em frações de segundo sem duplicar células. Uma camada de pós-processamento tabular identifica continuidades entre páginas consecutivas, higieniza campos numéricos/financeiros eliminando espaços e símbolos de moeda, aglutina linhas órfãs de descrições longas em tabelas sem grade, e disponibiliza exportadores dedicados para SQL padrão (vírgula + ponto decimal) e Excel nacional (ponto-e-vírgula + vírgula decimal + UTF-8 BOM).

**Architecture Diagram:**

```mermaid
graph TD
    PDF[PDF de Entrada SMS] --> DETECT[detector.py: Nativo vs Escaneado]
    DETECT --> EXTRACT[table_extractor.py: PyMuPDF table.extract]
    EXTRACT --> CONSOLIDATE[consolidate_tables: Fusão Multi-Páginas]
    CONSOLIDATE --> CLEAN[parse_financial_value & unwrap_lines: Higienização]
    CLEAN --> DISPATCH{Formatos de Saída}
    DISPATCH --> CSV_SQL[CSV SQL: 38.00 / delimitador ,]
    DISPATCH --> CSV_BR[CSV pt-BR: 38,00 / delimitador ; / BOM]
    DISPATCH --> XLSX[Excel XLSX: células float + visual estilizado]
    DISPATCH --> JSON[JSON API Schema]
    CSV_SQL --> DB[(MySQL producao.cismetro / Sistemas SMS)]
    CSV_BR --> EXCEL_USER[Usuário Final / Excel]
```

**Tech Stack:** Python 3.13, PyMuPDF 1.28+, Pandas 2.2, OpenPyXL 3.1, FastAPI 0.138, Pydantic 2.12, React 18, Vite 5.

**Spec:** [specs/convert.md](file:///e:/xampp/htdocs/planejadocs/specs/convert.md), [specs/openapi.yaml](file:///e:/xampp/htdocs/planejadocs/specs/openapi.yaml)

## Global Constraints

- Manter 100% de compatibilidade com os 69 testes existentes do backend e 8 testes do frontend.
- Toda docstring, especificação e mensagens de erro mantidas estritamente em **Português**.
- Nunca usar `git add -A` devido a diretórios sensíveis (`arquivos/`, `output/`).
- Python no host Windows deve ser invocado como `python3` (Microsoft\WindowsApps\python3.exe, Python 3.13).

---

### Task 1: Definir PyMuPDF como Motor Padrão no Backend e Schemas

**Files:**
- Modify: `backend/app/main.py:89,182`
- Modify: `backend/app/schemas.py:50-70`
- Test: `backend/tests/test_api.py`

**Interfaces:**
- Consumes: `table_engine: str = Form("pymupdf")`
- Produces: Respostas de extração utilizando PyMuPDF por padrão quando não especificado.

- [ ] **Step 1: Escrever teste de falha para verificar o motor padrão**

```python
def test_convert_tables_default_engine_is_pymupdf(client, table_pdf, monkeypatch):
    calls = []
    import app.main as main_mod
    orig_extract = main_mod.extract_tables
    def mock_extract(path, engine="pymupdf"):
        calls.append(engine)
        return orig_extract(path, engine=engine)
    monkeypatch.setattr(main_mod, "extract_tables", mock_extract)
    with open(table_pdf, "rb") as f:
        res = client.post("/convert/tables", files={"file": ("table.pdf", f, "application/pdf")})
    assert res.status_code == 200
    assert calls[0] == "pymupdf"
```

- [ ] **Step 2: Executar teste e confirmar o comportamento**
Run: `python3 -m pytest backend/tests/test_api.py -k test_convert_tables_default_engine_is_pymupdf -v`

- [ ] **Step 3: Ajustar default em `backend/app/main.py` e schemas**
Atualizar `table_engine: str = Form("pymupdf")` nas rotas `/convert` e `/convert/tables`.

- [ ] **Step 4: Executar testes da API para garantir regressão zero**
Run: `python3 -m pytest backend/tests/test_api.py -v`

- [ ] **Step 5: Commit**
```bash
git add backend/app/main.py backend/app/schemas.py backend/tests/test_api.py
git commit -m "feat(api): set pymupdf as default table extraction engine"
```

---

### Task 2: Sanitização Numérica Financeira (`parse_financial_value`)

**Files:**
- Modify: `backend/app/core/table_extractor.py`
- Test: `backend/tests/test_table_extractor.py`

**Interfaces:**
- Produces: `parse_financial_value(val_str: str | None) -> str`
  Retorna valor numérico com 2 casas decimais e separador ponto (`38.00`, `1100.00`) ou string vazia se nulo/inválido.
- Produces: `clean_table_financial_values(rows: list[list[str]]) -> list[list[str]]`
  Detecta colunas que contêm cabeçalho monetário (`VALOR`, `TOTAL`, `PREÇO`) e sanitiza as células.

- [ ] **Step 1: Escrever testes unitários para a função de higienização**

```python
from app.core.table_extractor import parse_financial_value, clean_table_financial_values

def test_parse_financial_value():
    assert parse_financial_value("R$ 33,34") == "33.34"
    assert parse_financial_value("3 8 , 0 0") == "38.00"
    assert parse_financial_value("1 . 1 0 0,00") == "1100.00"
    assert parse_financial_value("4 . 6 5 0 , 0 5") == "4650.05"
    assert parse_financial_value("3 1 3 ,44") == "313.44"
    assert parse_financial_value("150,00") == "150.00"
    assert parse_financial_value(None) == ""
    assert parse_financial_value("") == ""

def test_clean_table_financial_values():
    header = ["Código", "Procedimento", "Valor"]
    r1 = ["01", "Consulta", "R$ 33,34"]
    r2 = ["02", "Exame", "3 8 , 0 0"]
    cleaned = clean_table_financial_values([header, r1, r2])
    assert cleaned[1][2] == "33.34"
    assert cleaned[2][2] == "38.00"
```

- [ ] **Step 2: Executar teste para verificar falha**
Run: `python3 -m pytest backend/tests/test_table_extractor.py -k test_parse_financial_value -v`

- [ ] **Step 3: Implementar `parse_financial_value` e `clean_table_financial_values` em `table_extractor.py`**
Implementar o regex de remoção de `R$`, remoção de espaços intra-dígitos e formatação `f"{float(val):.2f}"`.

- [ ] **Step 4: Executar testes unitários e validar**
Run: `python3 -m pytest backend/tests/test_table_extractor.py -v`

- [ ] **Step 5: Commit**
```bash
git add backend/app/core/table_extractor.py backend/tests/test_table_extractor.py
git commit -m "feat(table): add financial value parsing and normalization"
```

---

### Task 3: Exportação de CSV SQL vs CSV pt-BR e Excel Tipado

**Files:**
- Modify: `backend/app/core/table_extractor.py`
- Modify: `backend/app/main.py:25-35`
- Test: `backend/tests/test_table_extractor.py`
- Test: `backend/tests/test_api.py`

**Interfaces:**
- Produces: `tables_to_csv(tables: list[dict], format: str = "sql") -> str`
  - `format="sql"`: separador `,`, decimal `.`, UTF-8
  - `format="pt_br"`: separador `;`, decimal `,`, UTF-8 BOM
- Produces: `tables_to_excel_bytes(tables: list[dict]) -> bytes`
  Células monetárias gravadas como números float com formato de exibição monetário/contábil (`#,##0.00`).

- [ ] **Step 1: Escrever testes unitários para os formatos CSV e tipagem Excel**

```python
def test_tables_to_csv_pt_br():
    t = [{"page": 1, "table_index": 0, "rows": [["Cod", "Valor"], ["01", "38.00"]]}]
    csv_ptbr = tables_to_csv(t, format="pt_br")
    assert "Cod;Valor" in csv_ptbr
    assert "01;38,00" in csv_ptbr
```

- [ ] **Step 2: Executar teste e validar falha**
Run: `python3 -m pytest backend/tests/test_table_extractor.py -k test_tables_to_csv_pt_br -v`

- [ ] **Step 3: Implementar suporte a `format="pt_br"` e tipagem no OpenPyXL**
Atualizar `tables_to_csv`, `_write_excel` e registrar `csv_ptbr` no dicionário de formatos de download do FastAPI (`_DOWNLOAD_FORMATS`).

- [ ] **Step 4: Executar suite de testes do extrator de tabelas**
Run: `python3 -m pytest backend/tests/test_table_extractor.py -v`

- [ ] **Step 5: Commit**
```bash
git add backend/app/core/table_extractor.py backend/app/main.py backend/tests/test_table_extractor.py
git commit -m "feat(export): support csv_ptbr and numeric typing in excel"
```

---

### Task 4: Aglutinação de Quebras de Linha em Tabelas Sem Grade

**Files:**
- Modify: `backend/app/core/table_extractor.py`
- Test: `backend/tests/test_table_extractor.py`

**Interfaces:**
- Produces: `unwrap_table_rows(rows: list[list[str]]) -> list[list[str]]`
  Identifica linhas órfãs (onde a coluna de código e a coluna de valor estão vazias) e concatena o texto nas colunas de descrição/grupo do registro anterior.

- [ ] **Step 1: Escrever teste com cenário reproduzido da tabela Cismetro 12-2025**

```python
from app.core.table_extractor import unwrap_table_rows

def test_unwrap_table_rows():
    raw_rows = [
        ["Código", "Grupo", "Descrição", "Valor"],
        ["01.01", "GRUPO A", "Procedimento com descrição longa", "38.00"],
        ["", "CONTINUAÇÃO", "continuação da descrição aqui", ""],
        ["01.02", "GRUPO B", "Outro procedimento", "55.00"]
    ]
    unwrapped = unwrap_table_rows(raw_rows)
    assert len(unwrapped) == 3
    assert unwrapped[1][0] == "01.01"
    assert unwrapped[1][1] == "GRUPO A CONTINUAÇÃO"
    assert unwrapped[1][2] == "Procedimento com descrição longa continuação da descrição aqui"
    assert unwrapped[1][3] == "38.00"
```

- [ ] **Step 2: Executar teste e validar falha**
Run: `python3 -m pytest backend/tests/test_table_extractor.py -k test_unwrap_table_rows -v`

- [ ] **Step 3: Implementar `unwrap_table_rows` em `table_extractor.py`**
Integrar `unwrap_table_rows` na consolidação de tabelas.

- [ ] **Step 4: Executar testes de validação**
Run: `python3 -m pytest backend/tests/test_table_extractor.py -v`

- [ ] **Step 5: Commit**
```bash
git add backend/app/core/table_extractor.py backend/tests/test_table_extractor.py
git commit -m "feat(table): merge wrapped continuation rows in gridless tables"
```

---

### Task 5: Atualização da Persistência por Tema (`storage.py`)

**Files:**
- Modify: `backend/app/core/storage.py`
- Test: `backend/tests/test_storage.py`

**Interfaces:**
- Modifies: `save_extraction(output_root, tema, source_name, markdown, tables) -> dict`
  Passa a persistir automaticamente:
  - `<stem>.tables.csv` (formato SQL padrão)
  - `<stem>.tables.pt_br.csv` (formato Excel Brasil)
  - `<stem>.tables.xlsx` (planilha Excel formatada)
  - `<stem>.tables.json` (JSON)

- [ ] **Step 1: Escrever teste para verificar arquivos adicionais gerados**

```python
def test_save_extraction_saves_all_table_formats(tmp_path):
    from app.core.storage import save_extraction
    tables = [{"page": 1, "table_index": 0, "rows": [["Cod", "Valor"], ["01", "38.00"]]}]
    out = save_extraction(str(tmp_path), "tema_teste", "doc.pdf", "# Markdown", tables)
    dir_path = Path(out["dir"])
    assert (dir_path / "doc.tables.csv").exists()
    assert (dir_path / "doc.tables.pt_br.csv").exists()
    assert (dir_path / "doc.tables.xlsx").exists()
    assert (dir_path / "doc.tables.json").exists()
```

- [ ] **Step 2: Executar teste e verificar falha**
Run: `python3 -m pytest backend/tests/test_storage.py -k test_save_extraction_saves_all_table_formats -v`

- [ ] **Step 3: Atualizar `save_extraction` em `storage.py`**
Gravar `.tables.pt_br.csv` e `.tables.xlsx` via `save_excel`.

- [ ] **Step 4: Executar testes de storage**
Run: `python3 -m pytest backend/tests/test_storage.py -v`

- [ ] **Step 5: Commit**
```bash
git add backend/app/core/storage.py backend/tests/test_storage.py
git commit -m "feat(storage): persist pt_br csv and excel alongside standard outputs"
```

---

### Task 6: Atualização do Frontend (`App.jsx`)

**Files:**
- Modify: `frontend/src/App.jsx`
- Modify: `frontend/src/api.js`
- Test: `frontend/src/api.test.js`

**Interfaces:**
- Adiciona botão de download direto para "CSV (SQL / Banco)" e "CSV (Excel BR)" no `DownloadBar`.
- Garante que a opção padrão no seletor de motor seja `PyMuPDF (Recomendado / Rápido)`.

- [ ] **Step 1: Atualizar testes do cliente HTTP `api.js` para suportar `format="csv_ptbr"`**
- [ ] **Step 2: Executar testes do frontend**
Run: `cd frontend && npm run test`
- [ ] **Step 3: Atualizar `App.jsx` e `api.js`**
- [ ] **Step 4: Executar build e testes do frontend**
Run: `cd frontend && npm run build && npm run test`
- [ ] **Step 5: Commit**
```bash
git add frontend/src/App.jsx frontend/src/api.js frontend/src/api.test.js
git commit -m "feat(frontend): add CSV SQL vs Excel BR download buttons"
```

---

### Task 7: Validação End-to-End com as 4 Tabelas SMS

**Files:**
- Test Script: `backend/tests/test_e2e_tabelas_sms.py`

**Interfaces:**
- Processa os 4 PDFs reais na raiz (`TABELA DE VALORES 01-08-2024`, `Tabela de Valores 01.04.2026`, `Cismetro 12-2025`, `tabela de serviços 12-2024`).
- Asserta 0 valores com espaços internos.
- Asserta 0 valores vazios onde há procedimentos.
- Asserta 100% de correspondência com as contagens oficiais de registros.

- [ ] **Step 1: Executar suite completa do backend**
Run: `python3 -m pytest backend/tests/ -v`
- [ ] **Step 2: Executar linter ruff**
Run: `python3 -m ruff check backend/`
- [ ] **Step 3: Atualizar `DOCUMENTACAO.md`**
Registrar a versão final atualizada e homologada.

