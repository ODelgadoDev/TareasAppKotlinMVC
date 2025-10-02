# 📝 TareasApp - Evidencia MVC en Kotlin (Android)

Este proyecto es una aplicación móvil sencilla desarrollada en **Android Studio (Kotlin)** como evidencia de la implementación del patrón **Modelo-Vista-Controlador (MVC)**.  
Forma parte de la materia **Diseño de Aplicaciones** en la **Universidad Tecnológica de Chihuahua (UTCH)**.

---

## 🚀 Funcionalidades
- Agregar nuevas tareas con título y descripción.
- Marcar tareas como completadas o pendientes (con estilo visual).
- Eliminar tareas con botón o gesto "swipe".
- Limpiar todas las tareas completadas.
- Estadísticas en tiempo real (total, completadas, pendientes).
- Vista vacía cuando no existen tareas.

---

## 🏗️ Arquitectura MVC

### **Modelo**
- `Tarea.kt`: Define una tarea (id, título, descripción, estado, fecha).
- `TareaManager.kt`: Administra la lista de tareas (CRUD, estadísticas, búsqueda).

### **Controlador**
- `TareaControlador.kt`: Intermediario entre vista y modelo.
    - Valida datos.
    - Envía resultados a la vista mediante callbacks.
    - Usa `sealed classes` para manejar resultados de forma clara.

### **Vista**
- `MainActivity.kt`: Pantalla principal, maneja eventos de usuario.
- `TareaAdapter.kt`: Adapter de RecyclerView que dibuja cada tarea.
- Layouts XML con Material Design (`activity_main.xml`, `item_tarea.xml`).

---

## 📸 Capturas de pantalla
*(Agrega tus screenshots aquí, ejemplo con `![Texto](ruta.png)`)*
- Pantalla inicial
- Agregar tarea
- Marcar completada
- Eliminar tarea
- Lista vacía

---

## 🔧 Tecnologías utilizadas
- **Lenguaje:** Kotlin (Android API 29 - Android 10)
- **IDE:** Android Studio 2025.1.3
- **UI:** Material Design Components
- **Lista:** RecyclerView + DiffUtil

---

## 📂 Estructura de paquetes

com.tuuniversidad.tareasapp
├── modelo/
│   ├── Tarea.kt
│   └── TareaManager.kt
├── controlador/
│   └── TareaControlador.kt
└── vista/
├── MainActivity.kt
├── TareaAdapter.kt
└── layouts (XML)

---

## 📖 Cómo ejecutar el proyecto
1. Clona el repositorio:
   ```bash
   git clone https://github.com/tuusuario/TareasApp.git
   
	2.	Abre la carpeta en Android Studio.
	3.	Sincroniza dependencias (Sync Now).
	4.	Ejecuta en un emulador Android o en tu dispositivo físico.

🙋 Autor

Jesús Orlando Delgado Azar
Estudiante de TSU en Desarrollo de Software Multiplataforma
Universidad Tecnológica de Chihuahua (UTCH)

Profesor: Mtro. Enrique Mascote

📚 Referencias
•	Android Developers. (s. f.). Guía de componentes de IU: RecyclerView. Google. Recuperado de https://developer.android.com/guide/topics/ui/layout/recyclerview
•	Kotlin Lang. (s. f.). Data classes y sealed classes en Kotlin. JetBrains. Recuperado de https://kotlinlang.org/docs/data-classes.html y https://kotlinlang.org/docs/sealed-classes.html
•	Mascote, E. (2025). tuto-dapps [Repositorio GitHub]. GitHub. Recuperado de https://github.com/EnriqueMascote/tuto-dapps
•	Mascote, E. (2025). Clase de Diseño de Aplicaciones – Evidencia MVC. Moodle UTCH. Material didáctico interno.pwd
