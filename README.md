# Configuración de Archivos de Entorno en Angular

Este proyecto utiliza archivos de entorno para manejar configuraciones específicas según el entorno (desarrollo, producción, etc.). A continuación, se detalla cómo configurar y utilizar estos archivos.

## Archivos de Entorno

1. **Archivo Base (`environment.ts`)**
   - Este archivo se encuentra en `src/environments/environment.ts`.
   - Contiene las configuraciones para producción y debe subirse al repositorio.
   - **Importante:** Los valores sensibles deben estar definidos con la convención `&&` para evitar exponer credenciales en el repositorio.

   Ejemplo:
   ```typescript
   import { Environment } from "../app/interfaces/environment.interface";

   export const environment: Environment = {
     production: true,
     apiUrl: '&api_url&'
   };
   ```

2. **Archivo de Desarrollo (`environment.development.ts`)**
   - Este archivo debe crearse en `src/environments/environment.development.ts` basado en el archivo `environment.ts`.
   - Contendrá las configuraciones específicas para el entorno local.
   - **No debe subirse al repositorio.** Asegúrate de agregarlo al archivo `.gitignore`.

   Ejemplo:
   ```typescript
   import { Environment } from "../app/interfaces/environment.interface";

   export const environment: Environment = {
     production: false,
     apiUrl: "http://localhost:3000/api"
   };
   ```

## Uso en Local

Para ejecutar el proyecto en local, asegúrate de que el archivo `environment.development.ts` esté configurado correctamente con los valores necesarios para tu entorno local. Luego, ejecuta el comando:

```bash
npm start
```

Este comando utilizará las configuraciones definidas en el archivo `environment.development.ts`.

## Configuración para Producción

En el entorno de producción, se utilizará un pipeline de CI/CD para reemplazar los valores definidos con la convención `&&` en el archivo `environment.ts`. Esto asegura que las credenciales y configuraciones sensibles se inyecten dinámicamente durante el despliegue.

Por ejemplo:
- El valor `&api_url&` será reemplazado por la URL de la API correspondiente al entorno de producción.

## Interfaz de Configuración

Todos los archivos de entorno deben implementar la interfaz definida en `src/app/interfaces/environment.interface.ts`. Si se agregan nuevas variables de entorno, estas deben ser declaradas en esta interfaz.

Ejemplo de la interfaz:
```typescript
export interface Environment {
  production: boolean;
  apiUrl: string;
}
```

## Resumen

- **Archivo `environment.ts`:** Subido al repositorio con valores `&&` para seguridad.
- **Archivo `environment.development.ts`:** Configurado para desarrollo local y excluido del repositorio.
- **Interfaz `Environment`:** Define las variables de entorno y debe actualizarse con cualquier nueva variable.

Con esta configuración, se asegura un manejo seguro y eficiente de las variables de entorno en el proyecto.
