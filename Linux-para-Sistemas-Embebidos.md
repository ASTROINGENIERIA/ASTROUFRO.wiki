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
- **Royalies** :  
- **Soporte de Hardware**:
- **Redes**:
- **Modularidad**:
- **Escalabilidad**:
- **Código Fuente**:
- **Soporte para Desarrolladores**:
- **Soporte Comercial**:
- **Herramientas**:


# Linux en Sistemas Embebidos
# Distribuciones de Linux a la medida
# Aspectos Básicos de Licenciamiento Open Source
# Organizaciones y standards
# Sumario
# Referencias