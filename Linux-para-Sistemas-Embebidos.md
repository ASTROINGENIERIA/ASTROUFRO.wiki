# Introducción
El Internet de Las Cosas (IoT) es una fuente de inspiración para visionarios e ingenieros, compuesta por una red de computadores de miles de millones de dispositivos conectados, los cuales permanentemente recolectan, analizan y entregan datos en tiempo real. Este paradigma promete ser la clave de una nueva era en las tecnologías de la información.

Los dispositivos que componen actualmente IoT presentan una serie de nuevos requerimientos y proporcionan funcional que antiguamente no estaba presente en los sistemas embebidos. Conectividad, a través de redes celulares en una de ellas, pero además se requieren herramientas de administración remota, configuración de software, actualizaciones, eficiencia energética, seguridad, etc.

Este marco de requerimientos dinámico presente en sistemas embebidos requiere generar un modelo distinto para construir las capas de software que operan este nuevo paradigma de hardware conectado.

# ¿Por qué usar Linux en Sistemas Embebidos?
Linux debutó como Sistema Operativo de Uso General (GPOS) para la arquitectura de PC x86.
Impulsado por el nacimiento de Internet, Linux permaneció fiel a sus orígenes como GPOS, en base a tres aspectos principales, los cuales fueron también la causa de el porqué Linux no fue considerado inicialmente como un SO para sistemas embebidos:
- **Sistema de Archivos**: Linux es un SO basado en archivos, el cual requiere un sistema de archivos sobre un dispositivo de almacenamiento en bloques con derechos de lectura y escritura. Los dispositivos de almacenamiento en bloques son normalmente discos duros magnéticos giratorios, los cuales presentan una serie de componentes mecánicos, los cuales no son muy prácticos para sistemas embebidos.
- **Unidad de Manejo de Memoria (MMU)**: Linux es un SO multitarea, el switch entre tareas requiere que los procesos individuales tengan un espacio privado de direcciones de memoria, el cual puede ser fácilmente mapeado en la memoria física, cuando el proceso esta corriendo en la CPU. Los microcontroladores que han sido usados normalmente en aplicaciones embebidas, no poseen este tipo de unidad de memoria.
- **Tiempo Real**: Algunos sistemas embebidos que ejecutan aplicaciones críticas podrían requerir respuestas donde el tiempo es un factor importante y linux lamentablemente no incluye la funcionalidad tiempo-real como parte de su kernel principal.

Sin embargo, los avances en las tecnologías de los semiconductores a ayudado a superar todas estas limitaciones mencionadas anteriormente. Memorias flash confiables y de bajo costo, poderosos sistemas-on-chip (SoC) que incluyen uno o mas núcleos de CPU con MMU y dispositivos periféricos en un solo chip, etc. han logrado despertar el interés de los ingenieros en reemplazar los microcontroladores por estos chips para sus soluciones embebidas.

Hoy en día, se observa un crecimiento explosivo por el uso de Linux en sistemas embebidos en diferentes industrias. Algunas de las razones de este crecimiento se mencionan a continuación:
- **Royalies** : Linux puede ser desarrollado sin ningun tipo de royalty.
- **Soporte de Hardware**: Linux soporta una gran variedad de dispositivos de hardware, incluyendo la mayoría de las architecturas de CPUs: ARM , Intel x86, MIPS, PowerPC y sus respectivas variantes de 32 y 64 bits.
- **Redes**: Linux soporta una gran variedad de protocolos de red. Aparte de TCP/IP, prácticamente cualquier protocolo de la capa física esta implementado.
- **Modularidad**: El Stack de Linux está compuesto por varios paquetes de software. Los usuarios pueden personalizar el Stack para que se ajuste exactamente a sus requerimientos.
- **Escalabilidad**: Linux puede escalar desde sistemas simples de una CPU hasta sistemas multicore, con grandes memorias, varias interfaces de red, etc.
- **Código Fuente**: Tanto el código fuente del Kernel de Linux, asi como el de sus paquetes de software incluidos en el Stack del sistema operativo (Linux OS Stack), está dosponible en forma libre.
- **Soporte para Desarrolladores**: Debido a sus caracteristicas de Open Source, Linux cuenta con una gran cantidad de desarrolladores activos, los cuales dan soporte rápidamente a eventuales nuevos dispositivos de hardware.
- **Soporte Comercial**: Existe un número creciente de vendedores de software y hardware, incluyendo a todos los productores de semiconductores y vendedores de software independientes que actualmente ofrecen productos y servicios de soporte para Linux.
- **Herramientas**: Linux provee miles de herramientas para desarrollo de software, que van desde compiladores para prácticamente todos los lenguajes de programación hasta un número creciente de herramientas para el moniteoreo de rendimiento y profiling, las cuales son importantes para el desarrollo de sistemas embebidos.


# Linux en Sistemas Embebidos (Landscape)
Existen en general diversos tipos de sistemas embebidos. La gran variedad de dispositivos de hardware, involucra la tarea de adaptación del software, en especial el software del sistema operativo, el cual debe contemplar los mecanismos de abstracción a través de sus bibliotecas e interfaces de aplicaciones (API).
No existe un sólo sistema que se ajuste a los requerimientos 
# Distribuciones de Linux a la medida

# Aspectos Básicos de Licenciamiento Open Source

# Organizaciones y standards

# Sumario

# Referencias
