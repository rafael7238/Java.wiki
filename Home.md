* WorkSpace -> Dentro dela tem a pasta .metadata, que são as configurações do Eclipse.
* Windows -> Perpective -> Perpective Java
* Create Projetct -> Nome: Exercicios
* Create Class na pasta SRC -> PrimeiroProgama.Java..Pacote com nome _1_Fundamentos
* Se pegarmos todos os arquivos da pasta SRC, podemos colocar em outro computador que funcionará o projeto

# Comentários
* // Comentário de 1 linha.
* /* Comentários de Várias Linhas*/
* /** Comentários do Tipo Java Doc

# Variáveis e Constantes
* Constante -> inserir antes do tipo da variável a palavra FINAL
## Inferência de Tipo:
* var a = 4.5;  //Quando criamos uma variável do tipo VAR, temos que inicializar ela automaticamente com algum valor.

# Jshell
* Inserir o comando Jshell, que é um interpretador Java. 
* Se eu inserir no Jshell 5/9,  a resposta será 0, porque ele divide em números inteiros.
* Se inserir no Jshell 5.0/9.0, a resposta será 0.55555, porque ele divide em números do tipo double
* double v1 = 5;double v2=9; ystem.out.println(v1/v2);


# Tipos Primitivos
1. Byte -> apenas 1 byte de armazenamento. De -128 até +127
2. Short -> 2 bytes de armazenamento. De -32.767 até +32.767
3. Int -> 4 bytes de armazenamento. De 2 bilhoes
4. Long -: 8 bytes de armazenamento. Número bem grande
5. Double -> 8 Bytes. Dobro do float.
6. Float -> 4 Bytes.
7. Char -> 
8. Boolean -> V ou F. 
* Tudo em Java é Objetos, menos os tipos Primitivos. Entretanto existe os Wrappers, que são Classes dos tipos primitivos.

# String
* String s = "Boa Tarde";
* System.out.println(s.concat("!!!!!"));
* System.out.println(s.concat(s+"!!!!"));
* System.out.println(s.endsWith("Boa"));
* System.out.println(s.startsWith("Boa"));
* System.out.println(s.toLowerCase().startsWith("boa"));
* System.out.println(s.toLowerCase().length());
* System.out.println(s.equalsIgnoreCase("boa tarde"));

#  Wrappers
* Byte b = 100;
* Short  s = 1000;
* Integer i = 1000;//Integer.parseInt(entrada.next()); //int (tipo primitivo)
* Long l = 10000L;
* Boolean bo = Boolean.parseBoolean("true");
* Character c = '#';
* Float f = 123.10F;
* Double d = 123.1047;*
* System.out.println(b.byteValue());
* System.out.println(s.toString());

# Conversões dos tipos primitivos
* Implícitas e Explícitas -> Java não analisa Valores, analisa tipos
* Implícitas -> Consegue fazer dos valores menores para os maiores. (Ex: Short para Int).
* Explícitas -> Quando converte de um tipo de maior valor para o menor (Ex: Int para Short).
* double a = 1; //conversao implicita
* System.out.println(a);
* float c = 1.1233456988F;
* float b = (float) 1.1233456988; //Conversão Explícita (Cast), pode perder valor. Nesse caso, truncou o valor.
* double d = 1.1233456988;
* System.out.println(c);
* System.out.println(b);
* System.out.println(d); //Não truncou o valor
* int i = 240;
* byte bb = (byte)i;
* System.out.println(bb); //Aqui foi para -16, porque o valor de 240 ultrapassou o valor do Range do Byte.

# Conversões Número para String
* Integer num1 = 1000;
* System.out.println(num1.toString().length());
* System.out.println(Double.toString(10.587));
* String valor1= JOptionPane.showInputDialog("Digite o primeiro número");
* System.out.println(valor1);
* double numero1 =Double.parseDouble(valor1);
* //BigDecimal -> Para precisão
