* **Rota:** _v1/Juros/taxaJuros_
* **Request:** _Objeto JSON com propriedade única chamada "taxaJuros" que recebe um número decimal. Ex: 10 é igual a 10%_
* **Response:** _Objeto JSON com duas propriedades (id e taxaJuros), a primeira é um guid e a segunda é a taxa de juros em sua forma pronta para cálculos. Ex: 0.1 é igual a 10%_