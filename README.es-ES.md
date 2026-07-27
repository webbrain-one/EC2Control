<div align="center">

# EC2Control

<img src="assets/logo.png" alt="EC2 Control Logo" width="200"/>

Una herramienta conveniente para gestionar las operaciones de inicio, detención y reinicio de instancias de EC2

**Español** | [简体中文](./README_CN.md)

![Build Status](https://img.shields.io/github/actions/workflow/status/1zero224/EC2Control/build.yml)
![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python)
![Flet](https://img.shields.io/badge/Flet-0.23.0+-02569B?logo=flutter)
![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazon-aws)
![Boto3](https://img.shields.io/badge/Boto3-1.26.0+-FF9900?logo=amazon-aws)
![License](https://img.shields.io/badge/License-MIT-green)

![Preview](assets/preview-en.jpg)

</div>

## Características

- Visualización de instancias de EC2 en todas las regiones de AWS
- Inicio, detención y reinicio de instancias con un solo clic
- Filtrado por región
- Fijar instancias en la parte superior
- Alternancia entre tema oscuro y claro
- Cambio de interfaz entre inglés y chino


## Guía del Usuario

### 1. Descargar la Aplicación

Dirígete a la página de [Releases](https://github.com/1zero224/EC2Control/releases) y descarga el último archivo `EC2Control-vx.x-Windows.exe`.

### 2. Instalar AWS CLI

Visita la [Guía de Instalación Oficial de AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) y sigue las instrucciones.

**Verificar instalación:**
```bash
aws --version
```

### 3. Crear Usuario IAM y Configurar Permisos

1. Inicia sesión en la [Consola de AWS IAM](https://console.aws.amazon.com/iam/)
2. Ve al panel de Políticas, haz clic en "Crear política", selecciona "Editor de políticas - JSON" y pega la siguiente política:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "EC2ReadPermissions",
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeInstances",
                "ec2:DescribeInstanceStatus",
                "ec2:DescribeRegions",
                "ec2:DescribeTags",
                "ec2:GetConsoleScreenshot",
                "ec2:GetConsoleOutput"
            ],
            "Resource": "*"
        },
        {
            "Sid": "EC2WritePermissions",
            "Effect": "Allow",
            "Action": [
                "ec2:StartInstances",
                "ec2:StopInstances",
                "ec2:RebootInstances"
            ],
            "Resource": "*"
        }
    ]
}
```

3. Ve al panel de Usuarios, haz clic en "Crear usuario", luego en la página de "Establecer permisos", haz clic en "Adjuntar políticas directamente" y selecciona la política que acabas de crear.
4. En la página de detalles del usuario, haz clic en "Credenciales de seguridad", crea una clave de acceso, selecciona el caso de uso "Command Line Interface (CLI)" y guarda el Access Key ID y el Secret Access Key.

### 4. Configurar Credenciales de AWS

Utiliza el comando `aws configure` para configurar las credenciales:

```bash
aws configure
```

Introduce lo siguiente cuando se te solicite:

```
AWS Access Key ID [None]: Tu Access Key ID
AWS Secret Access Key [None]: Tu Secret Access Key
Default region name [None]: Región predeterminada (ej., us-east-1, introduce tu región más utilizada)
Default output format [None]: json
```

### 5. Iniciar la Aplicación

Haz doble clic en `EC2Control-vx.x-Windows.exe` para comenzar a usar la aplicación.


## Guía de Desarrollo

### Instalar Dependencias

Dependencias principales del proyecto:

- **boto3** (>=1.26.0) - SDK de AWS para Python
- **flet** (>=0.23.0) - Framework de GUI multiplataforma
- **pyinstaller** (>=5.13.0) - Herramienta de empaquetado

Instalar todas las dependencias:

```bash
pip install -r requirements.txt
```

### Herramientas de Calidad de Código (Opcional)

El proyecto utiliza las siguientes herramientas para la revisión y formato de código (solo entorno de desarrollo):

```bash
pip install ruff black isort
```

### Ejecutar la Aplicación

```bash
python main.py
```

### Crear Ejecutable

```bash
flet pack main.py --name "EC2Control" --icon "assets/icon.ico" --product-name "EC2Control"
```

El ejecutable se generará en el directorio `dist`.

> **Calidad de Código:** Este proyecto utiliza Ruff, Black e isort para los controles de calidad de código. Consulta `pyproject.toml` para la configuración. El CI ejecuta las revisiones automáticamente.

### Estructura del Proyecto

```
aws_ec2_gui/
│
├── .github/                     # Configuración de GitHub
│   └── workflows/               # Flujos de trabajo de GitHub Actions
│       ├── build.yml            # Construcción y revisiones de calidad
│       └── release.yml          # Lanzamiento automático
│
├── assets/                      # Recursos estáticos
│   ├── logo.png                 # Logo
│   └── icon.ico                 # Icono
│
├── src/                         # Código fuente
│   ├── config/                  # Módulo de configuración
│   │   ├── __init__.py
│   │   ├── constants.py         # Constantes
│   │   └── settings.py          # Gestión de ajustes
│   │
│   ├── core/                    # Lógica de negocio central
│   │   ├── __init__.py
│   │   ├── ec2_service.py       # Wrapper del servicio EC2
│   │   └── cache_manager.py     # Gestión de caché
│   │
│   ├── ui/                      # Interfaz de usuario
│   │   ├── __init__.py
│   │   ├── app.py               # UI principal de la aplicación
│   │   ├── components/          # Componentes de UI
│   │   │   ├── __init__.py
│   │   │   ├── toolbar.py       # Barra de herramientas
│   │   │   ├── instance_table.py # Tabla de instancias
│   │   │   └── console.py       # Salida de consola
│   │   └── themes/              # Sistema de temas
│   │       ├── __init__.py
│   │       ├── i18n.py          # Internacionalización
│   │       └── font_scale.py    # Escalado de fuente
│   │
│   ├── utils/                   # Funciones de utilidad
│   │   ├── __init__.py
│   │   └── screen_utils.py      # Utilidades de pantalla
│   │
│   └── main.py                  # Entrada de la aplicación
│
├── main.py                      # Script de lanzamiento
├── requirements.txt             # Dependencias del proyecto
├── pyproject.toml               # Configuración de calidad de código
├── README_CN.md                 # Documentación en chino
└── README.md                    # Documentación en inglés
```


## Contribuir

Siéntete libre de enviar informes de errores y pull requests; todas las contribuciones son apreciadas.


## Licencia

Este proyecto es de código abierto bajo la [Licencia MIT](LICENSE).
