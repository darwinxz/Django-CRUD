# Django CRUD — Autenticación, Empleados y Cargos

Aplicación Django con autenticación de usuarios, CRUD de tareas, cargos y empleados, exportación a Excel/PDF y filtros. Construida con **Django 6.0**, **Bootstrap 5** y **Font Awesome**.

---

## Funcionalidades

| Módulo | Tipo de vistas | Operaciones |
|---|---|---|
| **Tareas** | FBV | Listar, Crear, Detalle/Editar |
| **Cargos** | FBV | Listar, Crear, Editar, Eliminar |
| **Empleados** | CBV | Listar, Crear, Editar, Eliminar |

- **Autenticación**: Registro, inicio de sesión, cierre de sesión
- **Rutas protegidas**: `@login_required` y `LoginRequiredMixin`
- **Búsqueda**: Filtro de texto en tiempo real (cliente) + filtro server-side
- **Paginación**: 10 registros por página
- **Exportación**: Excel (openpyxl) y PDF (reportlab)
- **Notificaciones**: Mensajes flash tipo toast
- **Interfaz**: Bootstrap 5 responsive, modales de confirmación

---

## Requisitos

- Python 3.12+
- pip

## Instalación

```bash
# Clonar el repositorio
git clone <repo-url>
cd django_prueba

# Crear y activar entorno virtual
python -m venv venv
.\venv\Scripts\activate    # Windows
source venv/bin/activate   # Linux/macOS

# Instalar dependencias
pip install -r requirements.txt

# Migrar base de datos
python manage.py migrate

# Crear superusuario (opcional)
python manage.py createsuperuser

# Iniciar servidor
python manage.py runserver
```

---

## Estructura del proyecto

```
django_prueba/
├── djangocrud/                   # Configuración del proyecto
│   ├── settings.py
│   └── urls.py
├── tasks/                        # App de autenticación y tareas (FBV)
│   ├── views.py
│   ├── models.py
│   ├── forms.py
│   └── templates/
│       ├── base.html             # Layout principal
│       ├── home.html             # Dashboard
│       ├── signup.html
│       ├── signin.html
│       ├── tasks.html
│       ├── tasks.detail.html
│       └── create_task.html
├── employees/                    # App de cargos y empleados
│   ├── views_position.py         # Cargos (FBV)
│   ├── views_employee.py         # Empleados (CBV)
│   ├── views_export.py           # Exportación Excel/PDF
│   ├── models.py
│   ├── forms.py
│   ├── urls.py
│   └── templates/employees/
│       ├── position_list.html
│       ├── position_form.html
│       ├── position_confirm_delete.html
│       ├── employee_list.html
│       ├── employee_form.html
│       └── employee_confirm_delete.html
├── manage.py
└── requirements.txt
```

---

## Rutas de la API

### Autenticación
| Ruta | Método | Descripción |
|---|---|---|
| `/signup/` | GET/POST | Registro de usuario |
| `/signin/` | GET/POST | Inicio de sesión |
| `/logout/` | GET | Cerrar sesión |

### Tareas (FBV)
| Ruta | Método | Descripción |
|---|---|---|
| `/tasks/` | GET | Listar tareas pendientes |
| `/tasks/create/` | GET/POST | Crear tarea |
| `/tasks/<id>/` | GET/POST | Detalle y editar tarea |

### Cargos (FBV)
| Ruta | Método | Descripción |
|---|---|---|
| `/positions/` | GET | Listar cargos |
| `/positions/create/` | GET/POST | Crear cargo |
| `/positions/<id>/update/` | GET/POST | Editar cargo |
| `/positions/<id>/delete/` | POST | Eliminar cargo |
| `/positions/export/excel/` | GET | Exportar a Excel |
| `/positions/export/pdf/` | GET | Exportar a PDF |

### Empleados (CBV)
| Ruta | Método | Descripción |
|---|---|---|
| `/employees/` | GET | Listar empleados |
| `/employees/create/` | GET/POST | Crear empleado |
| `/employees/<id>/update/` | GET/POST | Editar empleado |
| `/employees/<id>/delete/` | POST | Eliminar empleado |
| `/employees/export/excel/` | GET | Exportar a Excel |
| `/employees/export/pdf/` | GET | Exportar a PDF |

---

## Filtros disponibles

### Empleados
| Parámetro | Ejemplo | Descripción |
|---|---|---|
| `q` | `?q=juan` | Buscar por nombre, apellido o correo |
| `position` | `?position=1` | Filtrar por cargo |
| `status` | `?status=active` | Filtrar por activo/inactivo |

### Cargos
| Parámetro | Ejemplo | Descripción |
|---|---|---|
| `q` | `?q=desarrollador` | Buscar por nombre o descripción |

---

## Dependencias

```
asgiref==3.11.1
Django==6.0.6
openpyxl==3.1.5
reportlab==5.0.0
sqlparse==0.5.5
tzdata==2026.2
```

---

## Licencia

MIT
