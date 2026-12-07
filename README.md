# Mis Finanzas

App personal de finanzas para iPhone (web app instalable): gastos e ingresos, presupuesto con alertas, plan de pagos del mes con recordatorios en el Calendario, buscador de movimientos con subtotal y exportación a Excel con dashboard.

Este repositorio solo tiene el código. Las cifras personales no están aquí: se cargan desde un archivo la primera vez y se guardan solo en el teléfono.

## Instalar en el iPhone
1. Abrir la dirección de la app en **Safari**.
2. Tocar **Compartir** → **Agregar a pantalla de inicio**.
3. Abrir la app desde el ícono y tocar **Cargar mis datos**.

Incluye [ExcelJS](https://github.com/exceljs/exceljs) 4.4.0 (licencia MIT, ver `exceljs-LICENSE.txt`).

## Sincronizar dos teléfonos (opcional)
Con `firebase-config.js` lleno, la app pide iniciar sesión (Firebase Authentication con correo/contraseña) y sincroniza los datos del hogar en Firestore (`hogares/{uid}`). Si se deja en `null`, funciona solo en el teléfono.

Incluye el SDK de Firebase 10.14.1 (licencia Apache-2.0).
