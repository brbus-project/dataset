# Dataset BRBus

O dataset BRBus é um dataset criado com os dados espaciais dos ônibus disponibilizados por APIs das seguintes cidades brasileiras:

- [Curitiba (PR) - Urbanização de Curitiba S/A (URBS)](https://www.urbs.curitiba.pr.gov.br)
- [Brasília - Secretaria de Transporte e Mobilidade de Brasília (Semob)](https://semob.df.gov.br)
- [Rio de Janeiro (RJ) - Empresa Municipal de Informática (IplanRio)](https://iplanrio.prefeitura.rio)
- [São Paulo (SP) - São Paulo Transporte S/A (SPTrans)](https://www.sptrans.com.br)

## Dicionário de dados

Os dados estão salvos em arquivos CSV contendo a seguinte estrutura:

| Campo | Descrição | Tipo |
|---|---|---|
| bus_id | Identificador do ônibus | Número | 
|  city | Cidade de operação do ônibus | Texto | 
|  city_code | Identificador da cidade de operação do ônibus na base de dados do IBGE | Número |
|  agency | Nome da operadora do ônibus | Texto | 
|  line_code | Código da linha do ônibus | Número |
|  line_url | URL para página da operadora da linha (Moovit) | Texto | 
|  line_fare | Tarifa da linha | Número |
|  is_adapted | Verificador de acessibilidade no ônibus | Número (0 = Falso, 1 = Verdadeiro) |
|  is_eletric | Indicador se o ônibus é eletrico ou não | Número (0 = Falso, 1 = Verdadeiro) |
|  latitude | Latitude do ônibus | Número |
|  longitude | Longitude do ônibus | Número |
|  bus_speed | Velocidade do veículo em km/h | Número |
|  bus_direction | Sentido da linha que o ônibus está operando | 1 = Ida , 2 = Volta
|  updated_at | Data/hora de obtenção da informação | Texto (ISO 8601) | 


## Prefixos
Para evitar duplicidade de valores, cada cidade possui um prefixo específico que é utilizado para gerar um novo ID dos ônibus e nomear os arquivos. 

| Cidade | Prefixo |
|---|---|
| Curitiba | CUR
| Brasília | BRA
| Rio de Janeiro | RIO
| São Paulo | SAO

## Como citar

Ao utilizar a coleta de junho de 2023, indique a revisão consultada para que outros pesquisadores possam reproduzir a análise. No GitHub, pressione `y` na página do arquivo para obter um link permanente. Os metadados de citação estão em [CITATION.cff](CITATION.cff).

```bibtex
@misc{brbus2023,
  author       = {{Projeto BRBus}},
  title        = {{BRBus}: a construção de um dataset de monitoramento geoespacial dos ônibus de cidades brasileiras},
  year         = {2023},
  howpublished = {Conjunto de dados, GitHub},
  url          = {https://github.com/brbus-project/dataset}
}
```

## Licença

A [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br) abrange a documentação original e os direitos que os autores do BRBus detêm sobre a seleção e a organização da base. Consulte o [texto integral da licença](LICENSE).

Os dados de terceiros permanecem sujeitos aos direitos e termos aplicáveis de suas fontes, incluindo as instituições listadas no início deste documento. A licença do projeto não concede direitos sobre materiais de terceiros.

Ao compartilhar o material licenciado, dê crédito ao Projeto BRBus, inclua links para o repositório e a licença, preserve os avisos de atribuição aplicáveis e indique eventuais alterações.
