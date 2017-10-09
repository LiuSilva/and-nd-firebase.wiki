# Usando Firebase no Android

Tutorial para utilizar o Firebase em um Projeto Android

## Configurando o Projeto

Passos necessários para configurar o Projeto Android para ser possível a comunicação com o Firebase.

1. Criar o Projeto do App no site do [Firebase Console](https://console.firebase.google.com);
2. Adicionar os dados do Projeto na configuração do Firebase preenchendo os campos:
    * **Package Name**: Colocar nome único dado no app (build.gradle >> applicationId)
    * **SHA-1**: para conseguir o SHA-1 do projeto android utilizar o comando `keytool` como se segue:
        ```bash
        keytool -exportcert -list -v \
        -alias androiddebugkey -keystore ~/.android/debug.keystore
        ```
   * Baixar o arquivo `google-services.json`, em seguida no Android Studio, mudar a perspectiva para `Project` e copiar o arquivo json para o diretorio `app`
3. Para configurar o arquivo inserido no projeto no Android Studio fazer o seguinte, usar o código informado na dialog do Firebase:
   - No arquivo `build.gradle` do projeto acrescentar, usar a perspectiva de Project para encontrar o arquivo:
     ```android
      buildscript {
          dependencies {
              classpath 'com.google.gms:google-services:3.1.0'
          }
      }
     ```
   - No No arquivo `build.gradle` do modulo `app` acrescentar no fim do arquivo o seguinte:
     ```android
      apply plugin: 'com.google.gms.google-services'
     ```

## Firebase Realtime Database

O Database salva os dados em uma estrutura de JSON. Para evitar conflitos, o Firebase cria chaves unicas chamadas de Push IDs, elas são chamadas assim pois são geradas com a função push. No Firebase JSON Arrays não são recomendados, é melhor usar JSON Dictionaries. É possível acessar os dados com um path, em que cada "diretorio" do path corresponde a um nível da hierarquia de pai e filhos da chave primaria na raiz.

### Adicionando Firebase Database no Projeto Android

1. Acrescenta a dependência do Firebase Realtime Database no arquivo `build.gradle` do app, verificar no site do [Firebase](https://firebase.google.com/docs/android/setup) a ultima versão para inserir no projeto:
    ```android
    compile 'com.google.firebase:firebase-database:11.4.2'
    ```

Os objetos abaixo são usados para ter acesso ao Database.
```java
private FirebaseDatabase mFirebaseDatabase; // ponto de acesso para o realtime database
private DatabaseReference mMessagesDatabaseReference; // uma parte especifica do database
```

Para inicializar os componentes utiliza:

```android
mFirebaseDatabase = FirebaseDatabase.getInstance();
mMessagesDatabaseReference = mFirebaseDatabase.getReference().child("messages");
```



