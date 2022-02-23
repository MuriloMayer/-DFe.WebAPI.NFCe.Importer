# DFe.WebAPI.NFCe.Importer

[![Build status](https://dev.azure.com/ibpt/DFe%20WebAPI/_apis/build/status/DFe.WebAPI.NFCe.Importer)](https://dev.azure.com/ibpt/DFe%20WebAPI/_build/latest?definitionId=212)

### Sobre 
O objetivo dessa aplicação é coletar as NFC's da fila de saída da WebDFe no Service Bus e armazená-las em formato JSON no banco de dados. 

### Script do Usuário
```
CREATE LOGIN ibpt_nfc_importer_webdfe WITH PASSWORD NnqVj41P5HfPbli0m0E3
GO
CREATE USER ibpt_nfc_importer_webdfe FOR LOGIN ibpt_nfc_importer_webdfe
GO
GRANT EXEC ON [DFe_Coleta] TO ibpt_nfc_importer_webdfe
GO
GRANT SELECT, UPDATE ON [DFe_Coleta].[dbo].[NFCe_Controle] TO ibpt_nfc_importer_webdfe
GO
GRANT INSERT ON [DFe_Coleta].[dbo].[NFCe] TO ibpt_nfc_importer_webdfe
GO
```

### Dados do Service Bus
---
| **Dado**       | Homologação| Produção |
| --------------------- | --- | ---|
| **Namespace:**        | servicebus-test.ibpt.org.br:9355/ns-dfe-webapi |  servicebus.ibpt.org.br:9355/ns-dfe-webapi |
| **Fila de Entrada:**  | nfc-collect-webdfe | nfc-collect-webdfe |
| **Fila de Saída:**    | nfc-result-webdfe | nfc-result-webdfe |
| **Lock Duration:**    | 2 min | 5 min |
| **Queue Settings:**   | Enable DeadLetter on Message Expiration | Enable DeadLetter on Message Expiration |
| **Max Delivery Count:**| 2 | 5 |
| **Max Queue Size:**   | 1 GB | MAX |
---
<br/>

### Dados do Banco de Dados
---
| **Dado**              |  Homologação| Produção |
| --------------------- | --- | --- |
| **Servidor:**         | SQL-IBPTEC-050 |  |
| **Base de Dados:**    | DFe_Coleta | DFe_Coleta |
| **Tabelas:**          | [dbo].[NFCe] <br/>[dbo].[NFCe_Controle] | [dbo].[NFCe] <br/>[dbo].[NFCe_Controle] |
| **Procedures:**       | [dbo].[USP_NFC_Importer] | [dbo].[USP_NFC_Importer] |
---

### Job's

- [Job](https://dev.azure.com/ibpt/DFe%20WebAPI/_wiki/wikis/DFe-WebAPI.wiki/23/SSIS)