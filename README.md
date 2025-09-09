# Estágio Digital Grid - Processamento de Faturas de Energia

Este repositório contém scripts em Python para:
- Parsing de PDFs pesquisáveis (pdfplumber, PyPDF2).
- OCR em PDFs/Imagens (Tesseract, Amazon Textract).
- Extração de padrões via Regex (datas, valores, CPF/CNPJ).
- Estruturação e validação de dados extraídos.

## 🚀 Tecnologias
- Python 3.10+
- pdfplumber, PyPDF2
- pytesseract, OpenCV
- re (Regex)
- pandas

## 📂 Estrutura
- `src/`: scripts principais.
- `samples/`: faturas de exemplo para teste.
- `notebooks/`: demonstração passo a passo.

## ▶️ Como rodar
```bash
# Criar ambiente virtual
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Instalar dependências
pip install -r requirements.txt

# Rodar parsing de PDF pesquisável
python src/pdf_parser.py samples/fatura_textual.pdf

# Rodar OCR em PDF imagem
python src/ocr_parser.py samples/fatura_imagem.pdf
