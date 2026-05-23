# Guía de Portafolio para LinkedIn (Sin Base de Datos Externa)

Esta versión del sistema de gestión óptica está diseñada para funcionar de manera **autónoma e interactiva** utilizando el navegador del usuario (`localStorage`). Contiene un **motor de base de datos simulado** precargado con **36 registros de prueba** con fechas relativas al día de hoy para que el panel de control siempre se vea vivo.

---

## 🔑 Credenciales para la Demo

Cualquier reclutador que visite tu demo interactiva puede iniciar sesión con:
- **Usuario:** `admin`
- **Contraseña:** `admin`

---

## 📄 Copiar y Pegar: Contenido para el `README.md` de tu GitHub
*(Copia todo el texto a continuación y úsalo como el archivo `README.md` de tu repositorio. Esto explicará perfectamente tu sistema a cualquier reclutador que entre a ver tu código).*

```markdown
# 🕶️ Óptica Roma - Sistema de Gestión Comercial y Clínico

Este es un sistema web diseñado a medida para optimizar el flujo administrativo, comercial y clínico de una óptica. Esta versión es una **demo interactiva autónoma** (sin base de datos externa) que opera localmente mediante `localStorage`, ideal para evaluación técnica y pruebas.

💻 **Demo en Vivo (GitHub Pages):** [Pega aquí tu enlace de GitHub Pages]
🔑 **Credenciales de Acceso:** Usuario: `admin` | Contraseña: `admin`

---

## 💡 ¿Qué puede evaluar un Reclutador en este sistema?

Este proyecto demuestra competencias en el desarrollo de software frontend estructurado, diseño de interfaz premium (UX/UI) y lógica de negocio compleja:

### 1. Panel de Control / Dashboard Dinámico
- **KPIs en Tiempo Real:** Muestra el stock total de monturas, ventas del día, ventas semanales acumuladas y el desglose de gastos pendientes.
- **Fechas Dinámicas:** Las estadísticas del panel nunca se ven vacías. Los registros de prueba se autogeneran relativos a la fecha de hoy para garantizar que los gráficos y totales muestren datos realistas.
- **Consulta Histórica:** Un filtro que permite consultar el estado exacto de ingresos y egresos de cualquier fecha pasada.

### 2. Gestión Clínica (Historial de Clientes)
- **Recetas Oftalmológicas Formateadas:** Módulo adaptado para registrar y mostrar fórmulas visuales detalladas (Esfera, Cilindro, Eje) para lunas de contacto o de monturas.
- **Búsqueda Avanzada:** Buscador inteligente por nombre, celular o código para un acceso inmediato al historial del cliente.

### 3. Lógica de Inventario Inteligente (Integridad de Datos)
- **Control de Lunas y Monturas:** Módulos CRUD completos para registrar existencias y precios de compra/venta.
- **Retorno Automático de Stock:** Al registrar una venta el stock disminuye. Si la venta se cancela o se elimina de la tabla, el sistema repone el stock automáticamente, previniendo discrepancias en el inventario.

### 4. Flujo de Caja y Finanzas
- **Pagos Parciales:** Soporte para compras "A Cuenta" con cálculo de saldo restante.
- **Pagos Mixtos:** Lógica de negocio que permite dividir el adelanto del cliente en múltiples métodos de pago (ej. Efectivo + Yape) reflejándose adecuadamente en el arqueo diario.
- **Módulo de Egresos:** Registro y categorización de egresos (laboratorio, servicios, almuerzos, etc.) con barra de progreso y metas para el pago de impuestos (SUNAT).

### 5. Reportes Profesionales
- **Exportación en PDF:** Generación dinámica de reportes PDF con diseño corporativo (usando `jsPDF` y `AutoTable`), permitiendo exportar listados filtrados por rango de fechas directamente en el dispositivo del usuario.

---

## 🛠️ Arquitectura Técnica de la Demo

- **Frontend:** HTML5 semántico, CSS3 Vanilla con variables personalizadas y diseño responsivo para móviles, JavaScript moderno (ES6+).
- **Base de Datos Simulada (Mock Engine):** Implementación de una clase contenedora `MockSupabaseClient` en `script.js` que emula de forma síncrona el comportamiento y la sintaxis de Supabase (CRUD, joins de tablas relacionales como `ventas` -> `clientes`, ordenamientos y filtrados lógicos).
- **Persistencia:** Almacenamiento local mediante `localStorage` que permite conservar los cambios realizados durante la sesión del usuario.
```
