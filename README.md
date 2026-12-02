# 🧪 Proyecto Final de Certificación: QA Automation (UI & API)

Suite de automatización de pruebas End-to-End (E2E) y de servicios REST desarrollada en **Python** con **Pytest** y **Selenium WebDriver**. El proyecto valida flujos funcionales críticos sobre la aplicación web [SauceDemo](https://www.saucedemo.com/) y pruebas de integración sobre la API pública [JSONPlaceholder](https://jsonplaceholder.typicode.com/).

---

## 🏗️ Arquitectura y Patrones Implementados

* **Page Object Model (POM):** Separación estricta entre la lógica de localización/interacción con la interfaz (`pages/`) y las aserciones de negocio (`tests/ui/`), heredando métodos con esperas explícitas (`WebDriverWait`) desde `BasePage`.
* **Data-Driven Testing (DDT):** Desacoplamiento de datos de prueba mediante archivos externos en formatos **JSON** (escenarios negativos de autenticación) y **CSV** (datos tabulares de clientes en checkout), procesados en `utils/data_loader.py` e inyectados con `@pytest.mark.parametrize`.
* **API Testing Automatizado:** Validación de endpoints REST (`GET`, `POST`, `DELETE`) mediante `requests`, verificando códigos de estado HTTP, estructura de claves JSON, tipos de datos y escenarios de error (`404 Not Found`).
* **Reportes HTML Autocontenidos y Evidencia Automática:** Generación de reportes con `pytest-html` y un *hook* personalizado (`pytest_runtest_makereport` en `conftest.py`) que captura pantallas automáticamente en formato PNG y las incrusta en Base64 dentro del reporte ante cualquier fallo en UI.

---

## 📁 Estructura del Proyecto

qa_automation_final/
│
├── data/                               # Fuentes de datos externas (DDT)
│   ├── login_data.json                 # Casos de prueba negativos de login
│   └── checkout_data.csv               # Datos de compradores para el checkout
│
├── pages/                              # Page Object Model (POM)
│   ├── base_page.py                    # Wrapper de Selenium y esperas explícitas
│   ├── login_page.py                   # Pantalla de inicio de sesión
│   ├── inventory_page.py               # Catálogo de productos, filtros y menú
│   ├── cart_page.py                    # Carrito de compras
│   └── checkout_page.py                # Proceso de compra (Info, Overview, Complete)
│
├── tests/                              # Suites de pruebas automatizadas
│   │   ├── test_login.py               # Login exitoso y parametrizado con JSON
│   │   ├── test_inventory.py           # Títulos, visibilidad de productos y UI
│   │   ├── test_cart.py                # Agregado y verificación de ítems en carrito
│   │   └── test_checkout.py            # Flujo E2E completo parametrizado con CSV
│   └── api/                            # Pruebas de integración REST (Requests)
│       └── test_jsonplaceholder_api.py # Métodos GET, POST, DELETE y manejo de errores
│
├── utils/                              # Utilidades y helpers
│   └── data_loader.py                  # Lectores de archivos JSON y CSV
│
├── screenshots/                        # Evidencias PNG generadas automáticamente ante fallos
├── conftest.py                         # Fixtures de WebDriver y hook de screenshots
├── pytest.ini                          # Configuración global y marcadores de Pytest
├── requirements.txt                    # Dependencias del proyecto
└── README.md                           # Documentación del proyecto

Dependencias:
Python 3.14.5, 
pytest-9.1.1, 
Faker: 40.54.0
check: 3.1.0 
html: 4.2.0 

🚀 Ejecución de las Pruebas
python -m pytest -v --html=reporte_final_qa.html --self-contained-html

Para ejecucion selctiva
python -m pytest -v tests/[Nombre del test especifico que desea ejecutar]

📋 Cobertura de Casos de Prueba
Autenticación: UItest_login.py Login exitoso (standard_user), usuario bloqueado, credenciales inválidas y campos vacíos (JSON).
Inventario: UItest_inventory.py Validación de título de página/pestaña, presencia de productos y visibilidad de componentes clave (menú, carrito, filtros).
Carrito: UItest_cart.py Agregado de producto, actualización de contador (badge), cambio de estado de botón y verificación dentro del carrito.
Checkout: E2EUItest_checkout.py Flujo completo desde login hasta confirmación de orden con múltiples clientes (CSV).
Endpoints: RESTAPItest_jsonplaceholder_api.py GET recurso válido (200), GET recurso inexistente (404), POST creación de recurso (201) y DELETE eliminación (200).
