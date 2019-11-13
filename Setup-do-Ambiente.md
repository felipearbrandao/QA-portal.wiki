## Sobre o ambiente

O projeto é desenvolvido no framework React Native, tendo como alvo a plataforma Android. Preferencialmente deve-se usar um sistema operacional Linux para o desenvolvimento, que é o sistema no qual o tutorial a seguir se baseia. Você vai precisar ter o Node, o CLI do React Native, a Java Development Kit e o Android Studio para
trabalhar no projeto.

## Node

A instalação do Node pode depender da sua distribuição, mas em geral deve ser algo simples de se fazer.

https://nodejs.org/en/download/package-manager/

## Java Development Kit

O React requer a versão 8 da JDK para funcionar, que deve ser instalada pelo sistema de gerenciamento de pacotes da sua distribuição.

## Ambiente de desenvolvimento Android

Primeiramente baixe e instale o Android Studio através de:

https://developer.android.com/studio/index.html

No setup de instalação, escolha a opção "Custom" e marque as caixas:

* Android SDK
* Android SDK Platform
* Android Virtual Device

Tendo instalado o Android Studio, ele irá instalar a versão mais nova da SDK, porém o React Native requer a SDK do Android 9, que deve ser instalada manualmente pelo Android Studio.

Para isso acesse "Configure" -> "SDK Manager" e selecione a aba "SDK Platforms". Marque a opção "Show Package Details" e busque por "Android 9 (Pie)" na lista de SDKs. Marque "Android SDK Platform 28" e "Intel x86 Atom_64 System Image" e clique em "Apply" para que o Android Studio baixe e instale a SDK.

## Configure a variável de ambiente ANDROID_HOME

O React Native requer algumas variáveis de ambiente para funcionar. Adicione-as no seu $HOME/.bash_profile ou $HOME/.bashrc:

* export ANDROID_HOME=$HOME/Android/Sdk
* export PATH=$PATH:$ANDROID_HOME/emulator
* export PATH=$PATH:$ANDROID_HOME/tools
* export PATH=$PATH:$ANDROID_HOME/tools/bin
* export PATH=$PATH:$ANDROID_HOME/platform-tools

## Usando a CLI do React Native

Você pode usar o npx, que já vem com o NodeJS, para rodar os comandos por exemplo:

* npx react-native run-android