# Downloader

**Biblioteca Java para baixar arquivos por HTTP e acompanhar o progresso.** A aplicação escolhe entre esperar pelo arquivo ou executar a transferência em segundo plano.

Java 11 · Gradle 6.8 · HttpURLConnection

## Primeiro download

O exemplo pressupõe que o projeto já está no classpath. Dentro de um método Java, configure o destino e escolha uma forma de execução.

```java
import downloader.DownloadBuilder;
import downloader.Downloader;
```

```java
DownloadBuilder pedido = new DownloadBuilder()
    .setUrl("https://example.org/")
    .setPath("downloads")
    .setFileName("exemplo.html")
    .setReadTimeOut(10_000)
    .setErrorConsumer(erro -> System.err.println(erro));

Downloader arquivo = new Downloader(pedido);
arquivo.download();
```

Para liberar a thread que iniciou a transferência, substitua a última linha por `arquivo.asyncDownload();`. Não chame os dois métodos para o mesmo pedido. O modo assíncrono envia a tarefa a um grupo compartilhado de quatro threads.

## Acompanhar a transferência

Adicione um observador ao pedido com `addListener` antes de iniciar o download. O método `onUpdate` recebe o progresso enquanto os blocos chegam. `onFinish` informa o término. Confira o estado recebido antes de tratar o arquivo como concluído.

O código cria as pastas necessárias e grava no caminho solicitado. Escolha um nome novo para preservar arquivos que já existem no destino. A porcentagem depende do tamanho informado pelo servidor.

## Compilar a partir do código

Com JDK 11, execute `./gradlew build` ou, no Windows, `.\gradlew.bat build`. Os artefatos ficam em `build/libs/`.

| Implementação | Responsabilidade |
| --- | --- |
| [DownloadBuilder](src/main/java/downloader/DownloadBuilder.java) | URL, destino, tempo limite, proxy e observadores |
| [Downloader](src/main/java/downloader/Downloader.java) | Conexão, gravação e execução assíncrona |
| [Eventos](src/main/java/downloader/listener) | Progresso e conclusão da transferência |

<details>
<summary>Coordenadas históricas de distribuição</summary>

Este repositório está arquivado. A disponibilidade dos pacotes antigos no serviço de distribuição não foi verificada. Para reproduzir o código desta versão, prefira o build local.

### Maven

```xml
 <repositories>
        <repository>
           <id>repsy</id>
            <url>https://repo.repsy.io/mvn/nightcrawler/utils/</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>downloader</groupId>
            <artifactId>Downloader-API</artifactId>
            <version>1.0.1.5</version>
        </dependency>
    </dependencies>
```

### Gradle

```groovy
repositories {
    maven {url 'https://repo.repsy.io/mvn/nightcrawler/utils/'}
}

dependencies {
 implementation 'downloader:Downloader:1.0.1.5'
}
```

</details>
