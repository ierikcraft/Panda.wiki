

El **Candado Verde** es el estándar de certificación de seguridad y confianza nativo del navegador **Panda**. 

Al igual que un certificado SSL tradicional encripta la conexión, el Candado Verde de Panda demuestra a los usuarios que tu página web es auténtica, está verificada y pertenece oficialmente al ecosistema de desarrolladores de ErikHub. Cuando un usuario entra a tu web desde Panda Browser, el icono del candado en la barra de direcciones se iluminará en color verde brillante.

---

## ⚙️ ¿Cómo funciona?

El proceso de verificación es descentralizado, ultrarrápido y ocurre en segundo plano sin ralentizar la carga de tu web:

1. El usuario entra a tu dominio utilizando **Panda Browser**.
2. Panda realiza una consulta invisible a la raíz de tu sitio buscando el archivo `panda.json`.
3. El navegador extrae tu **API Key** y la valida en tiempo real contra los servidores de Firebase (Realtime Database).
4. Si la firma criptográfica es correcta y coincide con el dominio registrado, el navegador cambia el estado de la interfaz y activa el Candado Verde.

---

## 🚀 Cómo conseguir el Candado Verde (Guía Paso a Paso)

Implementar la certificación de Panda en tu proyecto te tomará menos de 2 minutos. Sigue estos pasos:

### 1. Entra al Portal de Desarrolladores
Accede a [api.panda.erikhub.com](https://api.panda.erikhub.com) e inicia sesión de forma segura utilizando tu **ErikAccount**.

### 2. Registra tu Dominio
En el Dashboard, dirígete a la sección **Registrar Nuevo Dominio**. Introduce la dirección de tu página web (por ejemplo: `midominio.com` — *sin incluir https:// ni barras finales*) y pulsa en **Generar Clave**.

### 3. Obtén tu archivo `panda.json`
El sistema generará una API Key única vinculada a tu cuenta y a ese dominio específico (con el formato `pda_...`).
Tienes dos opciones para crear el archivo de validación:

* **Automática (Recomendada):** Haz clic en el botón de **Descarga** situado junto a tu nueva clave. El portal generará el archivo `panda.json` perfectamente formateado.
* **Manual:** Crea un archivo llamado exactamente `panda.json` y añade este código, sustituyendo los valores por tus datos:

```json
{
  "api": "TU_API_KEY_GENERADA_AQUI",
  "url": "[https://midominio.com](https://midominio.com)"
}
```

### 4. Sube el archivo a tu servidor
Sube el archivo `panda.json` a la **carpeta raíz** (root/public) de tu hosting o despliegue (Vercel, Netlify, Hostinger, etc.). 

Para comprobar que lo has hecho bien, deberías poder acceder a él desde el navegador escribiendo:
👉 `https://midominio.com/panda.json`

---

## 🎉 Verificación final

¡Ya lo tienes! Abre **Panda Browser**, navega hacia tu web y verás cómo el candado de la barra de direcciones se rellena y se pone verde al instante.