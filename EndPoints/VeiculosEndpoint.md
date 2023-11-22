# Veiculos

## Obter vários veiculos
Você pode resgatar os 50 primeiros veiculos registrado no sistema

<br>

```
GET: /delegacia/veiculo
```
> RESPONSE: status 200 application/json


<br>

### Filters
Para obter veiculos, você pode usar alguns filtros. Todos eles podem ser combinados entre si.

<br>

##### Pages
Os veiculos são divididos em páginas com 50 itens, você pode escolher qual página com o filtro __*page*__.

<br>

```
GET: /delegacia/veiculo?page=7
```
> RESPONSE: status 200 application/json

<br>

##### Cores
Você pode filtras os resultados com o filtro __*cor*__.
Retorna apenas os 50 primeiros itens, mais que isso utilizar o filtro __*page*__.

<br>

```
GET: /delegacia/veiculo?cor=VERMELHO
```
> RESPONSE: status 200 application/json

<br>

##### Tipos
Você pode filtras os resultados com o filtro __*tipo*__.
Retorna apenas os 50 primeiros itens, mais que isso utilizar o filtro __*page*__.

<br>

```
OPÇÕES:
        AUTOMOVEL
        MOTOCICLO
        CAMINHONETE
        REBOQUE
        MOTONETA
        CAMIONETA
        UTILITARIO
        CAMINHAO
        CAMINHAO_TRATOR
        SEMI_REBOQUE
        NAO_INFORMADO
        MICRO_ONIBUS
        TRATOR_RODAS
        ONIBUS
        CICLOMOTO
        SIDE_CAR
```

```
GET: /delegacia/veiculo?tipo=AUTOMOVEL
```
> RESPONSE: status 200 application/json

<hr>

## Obter Veiculo por ID
Você pode resgatar um veiculo pelo seu ID.

<br>

```
GET: /delegacia/veiculo/{id}
```
> RESPONSE: status 200 application/json

<hr>

## Obter Veiculo por Placa
Você pode resgatar as ocorrências a partir de uma placa de veiculo. Retorna as representações em formato de Veiculo.

<br>

```
GET: /delegacia/veiculo?placa=ABC1D23
```
> RESPONSE: status 200 application/json
