# DFe.WebAPI.NFCe.Importer

### Sobre 
O objetivo dessa aplicação é coletar as NFC's da fila de saída da WebDFe no Service Bus e armazená-las em formato JSON no banco de dados. 

### Script do Usuário
```
CREATE LOGIN ibpt_nfc_importer_webdfe WITH PASSWORD NnqVj41P5HfPbli0m0E3
GO
CREATE USER ibpt_nfc_importer_webdfe FOR LOGIN ibpt_nfc_importer_webdfe
GRANT EXEC ON [DFe_Coleta] TO ibpt_nfc_importer_webdfe
GRANT SELECT, UPDATE ON [DFe_Coleta].[dbo].[NFCe_Controle] TO ibpt_nfc_importer_webdfe
GRANT INSERT ON [DFe_Coleta].[dbo].[NFCe] TO ibpt_nfc_importer_webdfe
```

---
| **Informações**       | Homologação| Produção |
| --------------------- | --- | ---|
| **Namespace:**        | servicebus-test.ibpt.org.br:9355/ns-dfe-webapi |  servicebus.ibpt.org.br:9355/ns-dfe-webapi
| **Fila de Entrada:**  | nfc-collect-webdfe | nfc-collect-webdfe
| **Fila de Saída:**    | nfc-result-webdfe | nfc-result-webdfe
| **Servidor:**         | SQL-IBPTEC-050 |
| **Base de Dados:**    | DFe_Coleta | DFe_Coleta
| **Tabelas:**          | [dbo].[NFCe] <br/>[dbo].[NFCe_Controle] | [dbo].[NFCe] <br/>[dbo].[NFCe_Controle]
| **Procedures:**       | [dbo].[USP_NFC_Importer] | [dbo].[USP_NFC_Importer]
---


[![Build status](https://dev.azure.com/ibpt/DFe%20WebAPI/_apis/build/status/DFe.WebAPI.NFCe.Importer)](https://dev.azure.com/ibpt/DFe%20WebAPI/_build/latest?definitionId=212)