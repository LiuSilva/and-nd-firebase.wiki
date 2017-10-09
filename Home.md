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


