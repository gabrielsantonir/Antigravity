# Dashboard RDA THS - PETROBRAS

Dashboard interativo para consulta diária de dados de coletas e entregas da PETROBRAS.

## 📊 Funcionalidades

- **Upload de Excel**: Importa arquivo com abas "coletas" e "entregas"
- **Filtros Inteligentes**: Filtragem por data, nível de serviço, UF, cidade e status
- **Coluna Editável**: Adicione observações diretamente no dashboard
- **Exportação**: Baixe os dados filtrados com suas anotações em Excel

## 🚀 Como Usar Localmente

1. Instale as dependências:
```bash
pip install -r requirements.txt
```

2. Execute o dashboard:
```bash
streamlit run app.py
```

3. Acesse no navegador: `http://localhost:8501`

## 📁 Estrutura do Excel

O arquivo deve conter duas abas:

### Aba "coletas"
- CIDADE ORIGEM
- CIDADE DESTINO
- DTM
- EMPRESA ORIGEM
- OS
- DATA COLETA (ou DATA DE COLETA)
- NÍVEL DE SERVIÇO
- UF ORIGEM

### Aba "entregas"
- CIDADE ORIGEM
- UF ORIGEM
- CIDADE DESTINO
- UF DESTINO
- DTM
- NÍVEL DE SERVIÇO
- EMPRESA DESTINO
- PREVISÃO DE ENTREGA
- DATA DE ENTREGA
- EMBARQUE
- CTE

## 🔧 Tecnologias

- Python 3.8+
- Streamlit
- Pandas
- OpenPyxl

## 📝 Licença

Projeto desenvolvido para uso interno PETROBRAS.
