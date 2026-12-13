# Hola, soy Laura Velazquez 👋

Estudiante avanzada de **Ingeniería en Computación** en la Universidad Nacional de Río Negro (UNRN), Bariloche.
Docente técnica de nivel medio con más de 10 años de experiencia en educación técnica secundaria.

Me interesa especialmente el desarrollo de software para **sistemas embebidos**, **adquisición de datos** y **sistemas de misión crítica**.
En paralelo a mi carrera, me estoy formando de manera autodidacta en **Machine Learning**, trabajando con TensorFlow, Keras y PyTorch.

---

## 🛠️ Tecnologías y herramientas

**Lenguajes**
`Python` `C` `C++` `SQL` `MicroPython`

**Hardware embebido**
`ESP32` `Raspberry Pi 5` `MPU6050` `VL53L0X` `GPS NEO-6M`

**Machine Learning** *(en formación)*
`TensorFlow` `Keras` `PyTorch` `TensorFlow Lite`

**Otras herramientas**
`Git` `GitHub` `Linux` `Flask` `OpenCV` `threading` `pandas` `Jupyter`

---

## 🚁 Proyectos destacados


### [Nativa: reconocimiento de flora patagónica con IA](https://github.com/lauravelazquez25/flora-patagonica-ia)

Proyecto personal de punta a punta: un clasificador de imágenes que reconoce flora autóctona de la Patagonia y avisa cuando aparecen especies invasoras.

- **Demo pública:** probala con tus propias fotos en [Nativa en Hugging Face](https://huggingface.co/spaces/lauvelazquez/nativa) ([modelo publicado](https://huggingface.co/lauvelazquez/nativa-flora-patagonica))
- **Datos:** descarga automatizada de observaciones de GBIF/iNaturalist, limpieza y división en entrenamiento, validación y prueba
- **Modelo:** *transfer learning* con una CNN preentrenada sobre 15 especies, con ~82% de exactitud
- **Respuesta por niveles:** especie, género (*Nothofagus*) o "no estoy segura" con las 3 opciones más probables
- **Open-set:** clase "otra planta" (~60 especies) que baja las falsas alarmas ante especies desconocidas del 46% al 15%
- **Umbrales calibrados en validación:** la alerta de especie invasora tiene ≥97% de precisión
- **Proceso documentado:** notebooks reproducibles, un memo técnico por etapa, código en `src/` con ruff y pytest
- **Próximos pasos:** llevarlo a una app móvil que funcione sin conexión

### [AirWatch — Sistema embebido de monitoreo con dron](https://github.com/lauravelazquez25/Dron-Laboratorio-de-Sistemas-Embebidos)
Proyecto construido desde cero para la asignatura *Laboratorio de Sistemas Embebidos* (UNRN).

- Hardware: **ESP32** (control de vuelo, sensores, motores) + **ESP32-CAM** (transmisión de video)
- Sensores integrados: IMU (MPU6050), distancia (VL53L0X), GPS (NEO-6M)
- Comunicación inalámbrica vía WiFi y Bluetooth
- Programación en Python (MicroPython) y C++ (Arduino IDE)
- Diagrama de conexiones en Fritzing incluido

---

### [Stream concurrente desde dron — Raspberry Pi 5](https://github.com/lauravelazquez25/Stream-Dron-pi5-)
Proyecto integrador para *Introducción a los Sistemas Distribuidos y Paralelos* (UNRN), en articulación con el proyecto AirWatch.

- Transmisión de video en tiempo real desde cámara CSI embebida en Raspberry Pi 5
- Servidor HTTP embebido en Python con **Flask**
- Concurrencia con **threading** para captura y transmisión en paralelo sin bloqueos
- **Etapa 2 (en desarrollo):** incorporación de red neuronal con **TensorFlow Lite**
  para reconocimiento facial orientado a búsqueda y localización de personas

---

## 📚 Formación 
- 🎓 Técnica Universitaria en Computación- UNRN 
- 🎓 Ingeniería en Computación — UNRN (en curso)
- 🎓 Licenciatura en Ciberdefensa- UNDEF-FADENA (en curso)
  
- 📖 IBM AI Engineering Professional Certificate — Coursera (en progreso)
- 🏫 Becaria seleccionada — Escuela Internacional CACIC 2025
  *(curso: Inteligencia Artificial Generativa y Agentes Inteligentes)*

---

## 📫 Contacto

✉️ laurapamelavelazquez@gmail.com
📍 San Carlos de Bariloche, Río Negro, Argentina
