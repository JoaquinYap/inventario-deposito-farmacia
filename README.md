# Inventario del Depósito de Farmacia

Aplicación web para llevar el inventario de insumos de un depósito de farmacia, organizado por palet.

## Qué hace

- Lista todos los insumos con código, subíndice, descripción, cantidad y palet.
- Alta, edición y baja de insumos desde formularios web.
- Vista por palet: qué insumos hay en cada uno.

## Tecnologías

Python · Flask · SQLite · SQL · HTML (plantillas Jinja2)

## Cómo correrlo

```bash
pip install -r requirements.txt
python init_db.py   # crea la base de datos inventario.db
python app.py       # o: flask run
```

Después abrí <http://localhost:5000>.

## Estructura

```
app.py          rutas de la aplicación (listar, agregar, editar, eliminar, palets)
init_db.py      crea la tabla de insumos en SQLite
templates/      vistas HTML
static/         imágenes
```

## Próximos pasos

- [ ] Búsqueda por código o descripción
- [ ] Confirmación antes de eliminar un insumo
- [ ] Historial de ingresos y egresos
