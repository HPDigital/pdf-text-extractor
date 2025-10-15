# PDF Text Extractor

Un extractor simple y eficiente de texto desde archivos PDF a formato TXT usando PyMuPDF.

## 📋 Descripción

Esta herramienta permite extraer todo el texto de archivos PDF y guardarlo en archivos de texto plano (.txt). Es útil para:
- Procesar documentos PDF en lote
- Extraer contenido para análisis de texto
- Convertir PDFs a formato más accesible
- Preparar datos para procesamiento con IA/ML

## 🚀 Instalación

### Requisitos previos
- Python 3.7 o superior
- pip

### Pasos de instalación

1. Clona este repositorio:
```bash
git clone https://github.com/tu-usuario/pdf-text-extractor.git
cd pdf-text-extractor
```

2. Crea un entorno virtual (recomendado):
```bash
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
```

3. Instala las dependencias:
```bash
pip install -r requirements.txt
```

## 💻 Uso

### Uso básico

```python
from src.pdf_extractor import extraer_texto_pdf

# Ruta de tu archivo PDF
pdf_path = "ruta/al/archivo.pdf"

# Ruta donde guardar el archivo TXT
txt_output_path = "ruta/salida/output.txt"

# Extraer texto
extraer_texto_pdf(pdf_path, txt_output_path)
```

### Desde la línea de comandos

```bash
python src/pdf_extractor.py --input archivo.pdf --output salida.txt
```

### Ejemplo con carpetas

```bash
# Procesar todos los PDFs en una carpeta
python src/pdf_extractor.py --input-dir ./pdfs --output-dir ./textos
```

## 📁 Estructura del Proyecto

```
pdf-text-extractor/
├── src/
│   ├── __init__.py
│   └── pdf_extractor.py      # Script principal
├── examples/
│   └── ejemplo_uso.py         # Ejemplos de uso
├── tests/
│   └── test_extractor.py      # Tests unitarios
├── .gitignore
├── requirements.txt
├── README.md
└── LICENSE
```

## 🛠️ Características

- ✅ Extracción completa de texto de PDFs
- ✅ Soporte para PDFs multi-página
- ✅ Codificación UTF-8 para caracteres especiales
- ✅ Interfaz simple y fácil de usar
- ✅ Procesamiento en lote (opcional)

## 📝 Ejemplos

### Ejemplo 1: Extracción simple

```python
from src.pdf_extractor import extraer_texto_pdf

extraer_texto_pdf("documento.pdf", "texto_extraido.txt")
print("Texto extraído exitosamente!")
```

### Ejemplo 2: Procesar múltiples archivos

```python
from src.pdf_extractor import procesar_directorio

procesar_directorio("./pdfs_entrada", "./textos_salida")
```

## 🐛 Solución de Problemas

### Error: "No such file or directory"
- Verifica que la ruta del archivo PDF sea correcta
- Usa rutas absolutas si tienes problemas con rutas relativas

### Error: "Permission denied"
- Verifica que tengas permisos de lectura en el PDF
- Verifica que tengas permisos de escritura en la carpeta de salida

## 🤝 Contribuciones

Las contribuciones son bienvenidas! Por favor:
1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/NuevaCaracteristica`)
3. Commit tus cambios (`git commit -m 'Añade nueva característica'`)
4. Push a la rama (`git push origin feature/NuevaCaracteristica`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## ✍️ Autor

**Tu Nombre**
- GitHub: [@tu-usuario](https://github.com/tu-usuario)
- LinkedIn: [Tu Perfil](https://linkedin.com/in/tu-perfil)

## 🙏 Agradecimientos

- PyMuPDF por su excelente biblioteca
- La comunidad de Python por su apoyo continuo
