# Listup

O **Listup** é um aplicativo Android desenvolvido para facilitar a organização de compras de supermercado, permitindo planejar a compra tanto antes de ir ao mercado quanto acompanhá-la durante sua realização.

O aplicativo possui dois modos de utilização:

* **Modo Lista:** permite criar e organizar uma lista de compras, adicionando produtos e suas respectivas quantidades. A lista pode ser posteriormente convertida para o Modo Carrinho.
* **Modo Carrinho:** permite acompanhar a compra em tempo real, marcando os produtos conforme são adicionados ao carrinho e informando o preço unitário de cada item. O valor total da compra é calculado automaticamente com base na quantidade e no preço dos produtos.

Também é possível iniciar uma compra diretamente no Modo Carrinho, informando o preço dos produtos no momento em que eles são adicionados.

O aplicativo funciona **offline**, com os dados armazenados localmente no dispositivo.

## Screenshots

### Tela Inicial

![Tela Inicial](Screenshots/TelaInicial.png)

### Tela de Detalhes

![Tela de Detalhes](Screenshots/TelaDeDetalhes.png)

### Tela de Carrinho

![Tela de Carrinho](Screenshots/TelaDeCarrinho.png)

## Tecnologias

* **Xamarin.Forms** — desenvolvimento da aplicação Android
* **C#** — linguagem de programação
* **SQLite** — persistência local dos dados
* **MVVM** — arquitetura utilizada para organização e separação das responsabilidades da aplicação
* **Visual Studio** — ambiente de desenvolvimento

## Compilação e execução

Para compilar e o aplicativo Android, é necessário instalar o **Visual Studio Community** no Windows, com os componentes de desenvolvimento Xamarin. Após abrir o arquivo [Listup.sln](Project/Listup.sln) no Visual Studio, restaure os pacotes NuGet e selecione a plataforma Android como destino de compilação. Para executar, configure o modo de compilação para Release e gere o arquivo APK. Por fim, transfira o APK para o dispositivo Android e abra-o para realizar a instalação do aplicativo.

## Licença

O **Listup** é disponibilizado como um projeto de código aberto. Seu código pode ser utilizado, modificado e redistribuído, desde que os devidos créditos ao autor e ao projeto original sejam devidamente mantidos.

**Desenvolvido por Juan Lucas Cardoso**
