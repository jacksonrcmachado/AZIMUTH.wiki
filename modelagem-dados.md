> [Voltar para página anterior](https://github.com/jacksonrcmachado/AZIMUTH/wiki)

Está é a documentação sobre os dados do projeto.

## Modelo Conceitual

### buoy

| Colunas     | Tipo          | Descrição | Restrição | Valor Padrão | Exemplo | Obrigatório |
| ----------- | ------------- | --------- | --------- | ------------ | ------- | ----------- |
| id          | Number **PK** |           |           |              |         |             |
| isDeleted   | Boolean       |           |           |              |         |             |
| description | String        |           |           |              |         |             |
| timestamp   | Date          |           |           |              |         |             |

### location_data

| Colunas   | Tipo          | Descrição | Restrição | Valor Padrão | Exemplo | Obrigatório |
| --------- | ------------- | --------- | --------- | ------------ | ------- | ----------- |
| id        | Number **PK** |           |           |              |         |             |
| buoy_id   | Number **FK** |           |           |              |         |             |
| latitude  | Number        |           |           |              |         |             |
| longitude | Number        |           |           |              |         |             |
| timestamp | Date          |           |           |              |         |             |

### users

| Colunas   | Tipo          | Descrição | Restrição | Valor Padrão | Exemplo | Obrigatório |
| --------- | ------------- | --------- | --------- | ------------ | ------- | ----------- |
| id        | Number **PK** |           |           |              |         |             |
| name      | String        |           |           |              |         |             |
| email     | String        |           |           |              |         |             |
| password  | String        |           |           |              |         |             |
| isDeleted | Boolean       |           |           |              |         |             |
| timestamp | Date          |           |           |              |         |             |

<br>

> [Voltar para página anterior](https://github.com/jacksonrcmachado/AZIMUTH/wiki)