Una de las características de seguridad más destacadas del navegador Panda es nuestro distintivo **candado verde** en la barra de direcciones. A diferencia de un candado tradicional, este indicador señala que la página web es un sitio de extrema confianza verificado por el ecosistema.

## 📌 Estado Actual: Exclusivo de Erik
Por el momento, el candado verde es una función cerrada y **solo se activa en los dominios oficiales de Erik** (como *erikhub.com*, *ai.erikhub.com*, *eriksearch.vercel.app*). Esto garantiza a los usuarios que están utilizando las herramientas oficiales del ecosistema sin riesgo de suplantación.

Sin embargo, **dentro de poco este sistema se abrirá a todos los desarrolladores y creadores de contenido.**

## 🚀 Próximamente: Apertura a la comunidad

Cuando el sistema público se lance, cualquier propietario de una página web podrá verificar su sitio para que los usuarios de Panda vean el candado verde al visitarlo. 

El funcionamiento será el siguiente:

### 1. Panel de Control (API)
Todo el ecosistema se gestionará a través de **`api.panda.erikhub.com`**. Desde allí, los desarrolladores podrán registrarse y generar una clave API única para su proyecto.

### 2. Vinculación de URL
En el panel de `api.panda.erikhub.com`, el creador deberá especificar la **URL exacta** a la que corresponde esa API. Este paso es crucial para la seguridad del sistema.

### 3. Implementación del `panda.json`
El desarrollador deberá colocar un archivo llamado **`panda.json`** en su servidor web. Este archivo contendrá la API proporcionada por ErikHub. 

### 4. Verificación en tiempo real
Cuando un usuario navegue por internet con Panda, el navegador buscará y detectará automáticamente el archivo `panda.json` en las webs que visite. 
Al encontrarlo, Panda revisará la API y la comparará con la URL actual. **Si la URL coincide exactamente con la registrada en el sistema de verificación, el candado se iluminará en verde.** Si la URL no coincide (por ejemplo, si alguien roba el `panda.json` y lo pone en otra web maliciosa), el candado no se activará.

## ⚙️ Control y Confianza

* **Pausar la verificación:** Los desarrolladores tendrán control total sobre su verificación. Desde `api.panda.erikhub.com` podrán pausar su API con un solo clic, desactivando el candado verde de su web instantáneamente.
* **Información al usuario:** Para maximizar la transparencia y la confianza, una vez que este sistema esté implementado, los usuarios de Panda podrán hacer clic sobre el candado verde iluminado. Al hacerlo, se desplegará el siguiente mensaje oficial: 
  > *"Este sitio ha sido supervisado por Panda, es seguro navegar."*