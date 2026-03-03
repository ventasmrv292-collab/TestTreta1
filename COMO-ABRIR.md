# Cómo abrir la app

## Si PowerShell da error "la ejecución de scripts está deshabilitada"

**Opción rápida:** Usa **Símbolo del sistema (CMD)** en lugar de PowerShell.

- En Cursor: **Terminal → Nuevo terminal** y en la flecha ▼ elige **Command Prompt** o **cmd**.
- O: **Terminal → Seleccionar perfil predeterminado → Command Prompt**.
- Luego `cd C:\Users\moniq\Desktop\Trading` y sigue los pasos de abajo.

**Opción fija (solo una vez):** En PowerShell ejecuta:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
Escribe `S` (Sí) si pregunta. Después de eso, `npm` debería funcionar en PowerShell.

---

## 1. Abrir una terminal en la carpeta del proyecto

- En **Cursor** o **VS Code**: menú **Terminal → Nueva terminal** (o `` Ctrl+` ``).
- O en **Explorador de Windows**: ve a la carpeta `Trading`, en la barra de direcciones escribe `cmd` o `powershell` y pulsa Enter.

Asegúrate de estar dentro de la carpeta del proyecto, por ejemplo:
```text
C:\Users\moniq\Desktop\Trading
```

## 2. Instalar dependencias (solo la primera vez)

Usa **npm** (viene con Node.js). En la terminal escribe:

```bash
npm install
```

Espera a que termine (puede tardar un poco).

## 3. Arrancar la app

```bash
npm run dev
```

Deberías ver algo como:

```text
▲ Next.js 14.x.x
- Local:        http://localhost:3000
```

## 4. Abrir en el navegador

Abre el navegador (Chrome, Edge, Firefox…) y ve a:

**http://localhost:3000**

Ahí verás la app. Si no hay sesión, te llevará a la pantalla de **login**.

---

## Si no tienes Node.js instalado

1. Entra en: https://nodejs.org  
2. Descarga la versión **LTS**.  
3. Instala (siguiente, siguiente…).  
4. **Cierra y vuelve a abrir** Cursor o la terminal.  
5. Repite los pasos 2, 3 y 4 de arriba.

---

## Resumen rápido

```bash
cd C:\Users\moniq\Desktop\Trading
npm install
npm run dev
```

Luego abre **http://localhost:3000** en el navegador.
