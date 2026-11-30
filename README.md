# Pádel Store - Aplicación Móvil

## Descripción

Pádel Store es una aplicación de tienda deportiva especializada en productos de pádel, desarrollada originalmente con React y adaptada a dispositivos Android mediante Apache Cordova.

Este proyecto fue desarrollado como parte de una evaluación académica.

## Funcionalidades

- Visualización del catálogo de productos.
- Gestión del carrito de compras.
- Registro de clientes.
- Inicio y cierre de sesión.
- Visualización del perfil del cliente.
- Diseño adaptable a dispositivos móviles.

## Tecnologías utilizadas

- React
- JavaScript
- Bootstrap
- Firebase Authentication
- Firebase Firestore
- Firebase Storage Emulator
- Apache Cordova 13.0.0
- Cordova Android 15.0.0
- Android Studio
- Java JDK 17
- Gradle 8.14.2
- Android SDK 36

## Instalación y compilación

Clonar el repositorio:

```bash
git clone https://github.com/celmary/padel-store-mobile.git
cd padel-store-mobile
```

Instalar las dependencias:

```bash
npm install
```

Instalar Cordova:

```bash
npm install -g cordova
```

Agregar la plataforma Android:

```bash
cordova platform add android@15.0.0
```

Verificar los requisitos:

```bash
cordova requirements android
```

Generar el APK de prueba:

```bash
cordova build android
```

## Firma digital

El APK fue alineado mediante Zipalign, firmado digitalmente con APKSigner y verificado utilizando un certificado generado con Keytool.

La aplicación fue instalada y ejecutada en un emulador Android Pixel 7.

## Descarga de la aplicación

Versión 1.0 del APK firmado:

[Descargar APK](https://github.com/celmary/padel-store-mobile/releases/tag/1.0)

## Enlaces del proyecto

- [Repositorio web](https://github.com/celmary/padel-store)
- [Aplicación web en Netlify](https://padel-store.netlify.app)
- [Repositorio móvil](https://github.com/celmary/padel-store-mobile)

## Consideraciones

Firebase Storage fue implementado y probado mediante un emulador local. La carga de fotografías de perfil no se encuentra habilitada en producción.

## Autora

Celmary Lara

Proyecto académico - IPLACEX - 2026
