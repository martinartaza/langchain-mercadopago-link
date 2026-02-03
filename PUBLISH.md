# Guía para Publicar en PyPI

## Paso 1: Crear Cuenta en PyPI

1. Ve a https://pypi.org/account/register/
2. Crea una cuenta con tu email: martin.artaza@gmail.com
3. Verifica tu email
4. Habilita 2FA (Two-Factor Authentication) para seguridad

## Paso 2: Crear API Token

1. Ve a https://pypi.org/manage/account/
2. En la sección "API tokens", haz clic en "Add API token"
3. Nombre del token: `langchain-mercadopago-link`
4. Scope: Selecciona "Entire account" (o solo el proyecto si prefieres)
5. **IMPORTANTE**: Copia el token inmediatamente (solo se muestra una vez)
   - Formato: `pypi-xxxxxxxxxxxxx`
   - Guárdalo en un lugar seguro

## Paso 3: Instalar Herramientas de Build

```bash
cd langchain-mercadopago-link

# Asegúrate de estar en tu entorno virtual
pip install --upgrade build twine
```

## Paso 4: Verificar Archivos

Asegúrate de tener estos archivos:
- ✅ `pyproject.toml` o `setup.py`
- ✅ `README.md`
- ✅ `LICENSE`
- ✅ `MANIFEST.in`
- ✅ Carpeta `langchain_mercadopago_link/` con todos los módulos

## Paso 5: Limpiar Builds Anteriores

```bash
# Eliminar builds anteriores si existen
rm -rf dist/
rm -rf build/
rm -rf *.egg-info
```

## Paso 6: Construir el Paquete

```bash
# Construir el paquete (genera dist/ con .whl y .tar.gz)
python -m build
```

Esto creará:
- `dist/langchain_mercadopago_link-0.1.0-py3-none-any.whl`
- `dist/langchain-mercadopago-link-0.1.0.tar.gz`

## Paso 7: Verificar el Paquete (Opcional pero Recomendado)

```bash
# Verificar que el paquete esté bien construido
twine check dist/*
```

Deberías ver: `Checking dist/...: PASSED`

## Paso 8: Probar en TestPyPI (Recomendado)

**TestPyPI es un servidor de pruebas donde puedes probar antes de publicar en PyPI real.**

### 8.1: Crear cuenta en TestPyPI

1. Ve a https://test.pypi.org/account/register/
2. Crea cuenta (puede ser diferente a PyPI, pero usa el mismo email)
3. Crea API token en https://test.pypi.org/manage/account/

### 8.2: Subir a TestPyPI

```bash
# Subir a TestPyPI
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```

Te pedirá:
- Username: `__token__`
- Password: `pypi-tu-token-de-testpypi`

### 8.3: Probar instalación desde TestPyPI

```bash
# Probar instalación desde TestPyPI
pip install --index-url https://test.pypi.org/simple/ langchain-mercadopago-link
```

## Paso 9: Publicar en PyPI Real

Una vez que probaste en TestPyPI y todo funciona:

```bash
# Subir a PyPI real
twine upload dist/*
```

Te pedirá:
- Username: `__token__`
- Password: `pypi-tu-token-de-pypi-real`

## Paso 10: Verificar Publicación

1. Ve a https://pypi.org/project/langchain-mercadopago-link/
2. Deberías ver tu paquete publicado
3. Prueba instalación:
   ```bash
   pip install langchain-mercadopago-link
   ```

## Actualizar Versión (Para Futuras Versiones)

Cuando quieras publicar una nueva versión:

1. **Actualizar versión** en `pyproject.toml`:
   ```toml
   version = "0.1.1"  # Incrementar según semver
   ```

2. **Repetir pasos 5-9**:
   ```bash
   rm -rf dist/ build/ *.egg-info
   python -m build
   twine check dist/*
   twine upload dist/*
   ```

## Convenciones de Versionado (SemVer)

- **0.1.0** → **0.1.1**: Parches, correcciones de bugs
- **0.1.0** → **0.2.0**: Nuevas funcionalidades, compatibilidad hacia atrás
- **0.1.0** → **1.0.0**: Cambios mayores, posiblemente incompatibles

## Troubleshooting

### Error: "File already exists"
- La versión ya existe en PyPI
- Solución: Incrementa la versión en `pyproject.toml`

### Error: "Invalid credentials"
- Verifica que el token sea correcto
- Usa `__token__` como username (literalmente con los guiones bajos)

### Error: "Package name already taken"
- El nombre `langchain-mercadopago-link` ya está ocupado
- Solución: Cambia el nombre en `pyproject.toml` (ej: `langchain-mercadopago-link-martinartaza`)

## Notas Importantes

- ⚠️ **No puedes eliminar versiones** una vez publicadas en PyPI
- ⚠️ **No puedes reemplazar versiones** - siempre incrementa el número
- ✅ TestPyPI es perfecto para probar antes de publicar
- ✅ Los tokens de API son más seguros que usar contraseña
- ✅ Siempre verifica con `twine check` antes de subir
