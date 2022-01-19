# DFe.WebAPI.NFCe.Importer

### Sobre 
O objetivo dessa aplicação é coletar as NFC's da fila WebDFe do Service Bus e armazená-las em formato JSON no banco de dados. 

### Dependências
- Acesso a fila [nfc-result-webdfe] do Service Bus.
- Procedure [DFe_API].[dbo].[USP_NFC_Importer].

### Tabelas da Fila
- [DFe_API].[dbo].[NFCe]
