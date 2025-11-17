# homeguard
350
La aplicación está diseñada para ser completamente autocontenida y ejecutarse en cualquier navegador web moderno, sin necesidad de dependencias externas ni procesos de construcción.
Requisitos
•	Un navegador web moderno (Chrome).
Pasos de Ejecución
1.	Guardar el Archivo: Guarda el contenido del archivo index.html en tu computadora (ej. dentro de una carpeta llamada Homeguard-jpizarro).
2.	Abrir en Navegador: Abre el archivo index.html directamente. Simplemente haz doble clic en el archivo o arrástralo a la ventana de tu navegador.
3.	Interacción:
o	La aplicación se iniciará en la vista de Inicio (Login).
o	Presiona el botón "Iniciar Sesión" para navegar al área principal de pestañas.
o	Explora las pestañas inferiores y los botones de Notificaciones y Configuración en el encabezado superior derecho.
Nota: La aplicación no requiere de npm, node.js, ni configuración de entorno de Ionic, ya que utiliza la carga directa de librerías a través de CDN.
🛑 Problemas Enfrentados y Soluciones
El principal desafío fue simular la funcionalidad de un framework de desarrollo móvil dentro de un único archivo HTML, donde el enrutamiento y los componentes son típicamente más complejos.
Problema	Solución Implementada
Simulación de Enrutamiento: Ionic depende de sistemas de enrutamiento (como el Router de Angular o React) para navegar entre vistas.	Se implementó una función JavaScript (MapsTo) que gestiona la visibilidad de los contenedores principales (<ion-page>) alternando la clase CSS .active. Esto simula una transición de página simple.
Integración de Estilos: Asegurar que los componentes de Ionic se vean bien, mientras se utilizan utilidades de Tailwind.	Se cargaron ambos CDN y se usaron clases de Tailwind (ej. shadow-md, rounded-xl) para aplicar estilos de diseño y maquetación sin interferir con la estructura de los componentes base de Ionic.
Mensajes al Usuario: Evitar el uso de la función alert() nativa (que interrumpe la experiencia móvil).	Se creó un wrapper de la función alert que utiliza el componente nativo de Ionic <ion-alert>, proporcionando una experiencia de usuario más fluida.
Cumplimiento de la Navegación: Integrar todas las rutas del mapa (Ppal, Notif, Config, Historial, Servicio).	Se utilizó <ion-tabs> como el contenedor principal para las vistas Home, Historial y Servicio, y los accesos a Notificaciones y Configuración se ubicaron en el <ion-header> de la vista principal.

