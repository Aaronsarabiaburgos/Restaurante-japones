# Proyecto: Sistema de Restaurante Japonés en Culiacán
# Autor: Aarón Sarabia Burgos
# Fecha: 07/11/2025
# Propósito: Proyecto escolar para simular un sistema web completo de restaurante.

from flask import Flask, render_template, request, redirect, session, flash, url_for
from flask_sqlalchemy import SQLAlchemy

# Configuración inicial de la aplicación Flask
app = Flask(__name__)
# Clave secreta para manejar sesión y flashes
app.secret_key = 'tu_clave_secreta_aqui'
# Configuración de la base de datos SQLite
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///restaurante.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

# Inicialización de la extensión SQLAlchemy
db = SQLAlchemy(app)

# Definición de los modelos (tablas de la base de datos)
class Usuario(db.Model):
    # Tabla de usuarios (clientes y administradores)
    id = db.Column(db.Integer, primary_key=True)
    nombre = db.Column(db.String(100), nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)
    password = db.Column(db.String(128), nullable=False)
    es_admin = db.Column(db.Boolean, default=False)
    # Relaciones uno-a-muchos: un usuario puede tener muchos pedidos y reservas
    pedidos = db.relationship('Pedido', backref='usuario', lazy=True)
    reservas = db.relationship('Reserva', backref='usuario', lazy=True)

class Platillo(db.Model):
    # Tabla de platillos del menú
    id = db.Column(db.Integer, primary_key=True)
    nombre = db.Column(db.String(100), nullable=False)
    descripcion = db.Column(db.String(255))
    precio = db.Column(db.Float, nullable=False)
    # Relación uno-a-muchos: un platillo puede estar en muchos detalles de pedido
    detalles_pedido = db.relationship('DetallePedido', backref='platillo', lazy=True)

class Pedido(db.Model):
    # Tabla de pedidos realizados por los usuarios
    id = db.Column(db.Integer, primary_key=True)
    usuario_id = db.Column(db.Integer, db.ForeignKey('usuario.id'), nullable=False)
    fecha = db.Column(db.DateTime, nullable=False)
    total = db.Column(db.Float, default=0.0)
    # Relación uno-a-muchos: un pedido puede tener varios detalles
    detalles = db.relationship('DetallePedido', backref='pedido', lazy=True)

class DetallePedido(db.Model):
    # Detalle de cada pedido: qué platillos se piden
    id = db.Column(db.Integer, primary_key=True)
    pedido_id = db.Column(db.Integer, db.ForeignKey('pedido.id'), nullable=False)
    platillo_id = db.Column(db.Integer, db.ForeignKey('platillo.id'), nullable=False)
    cantidad = db.Column(db.Integer, nullable=False)

class Reserva(db.Model):
    # Tabla de reservas de mesa de usuarios
    id = db.Column(db.Integer, primary_key=True)
    usuario_id = db.Column(db.Integer, db.ForeignKey('usuario.id'), nullable=False)
    fecha_hora = db.Column(db.DateTime, nullable=False)
    num_personas = db.Column(db.Integer, nullable=False)

# Creación de las tablas en la base de datos (si no existen)
with app.app_context():
    db.create_all()

# Rutas principales de la aplicación
@app.route('/')
def index():
    # Página de bienvenida o inicio
    return render_template('index.html')

@app.route('/menu')
def menu():
    # Muestra la lista de platillos disponibles
    platillos = Platillo.query.all()
    return render_template('menu.html', platillos=platillos)

@app.route('/registro', methods=['GET', 'POST'])
def registro():
    # Formulario de registro de nuevos usuarios (clientes)
    if request.method == 'POST':
        nombre = request.form.get('nombre')
        email = request.form.get('email')
        password = request.form.get('password')
        # Creación del objeto Usuario y registro en la base de datos
        nuevo_usuario = Usuario(nombre=nombre, email=email, password=password, es_admin=False)
        db.session.add(nuevo_usuario)
        db.session.commit()
        flash('Registro exitoso. ¡Bienvenido!', 'success')
        return redirect(url_for('login'))
    return render_template('registro.html')

@app.route('/login', methods=['GET', 'POST'])
def login():
    # Formulario de inicio de sesión
    if request.method == 'POST':
        email = request.form.get('email')
        password = request.form.get('password')
        # Validación de credenciales
        usuario = Usuario.query.filter_by(email=email).first()
        if usuario and usuario.password == password:
            session['user_id'] = usuario.id
            session['is_admin'] = usuario.es_admin
            flash('Inicio de sesión exitoso', 'success')
            return redirect(url_for('index'))
        else:
            flash('Correo o contraseña incorrectos', 'error')
    return render_template('login.html')

@app.route('/logout')
def logout():
    # Cierra la sesión del usuario
    session.pop('user_id', None)
    session.pop('is_admin', None)
    flash('Sesión cerrada correctamente', 'info')
    return redirect(url_for('login'))

@app.route('/realizar_pedido', methods=['GET', 'POST'])
def realizar_pedido():
    # Procesamiento de nuevo pedido
    if 'user_id' not in session:
        flash('Debe iniciar sesión para realizar un pedido', 'warning')
        return redirect(url_for('login'))
    if request.method == 'POST':
        # Crear un nuevo pedido asociado al usuario actual
        nuevo_pedido = Pedido(usuario_id=session['user_id'], fecha=db.func.now(), total=0.0)
        db.session.add(nuevo_pedido)
        db.session.flush()  # Obtener el id del pedido antes de commit
        # Supongamos que el formulario envía campos 'platillo_<id>' con cantidad
        for clave, valor in request.form.items():
            if clave.startswith('platillo_') and valor:
                platillo_id = int(clave.split('_')[1])
                cantidad = int(valor)
                if cantidad > 0:
                    platillo = Platillo.query.get(platillo_id)
                    if platillo:
                        detalle = DetallePedido(pedido_id=nuevo_pedido.id, platillo_id=platillo_id, cantidad=cantidad)
                        db.session.add(detalle)
                        nuevo_pedido.total += platillo.precio * cantidad
        db.session.commit()
        flash('Pedido realizado con éxito', 'success')
        return redirect(url_for('index'))
    # Para GET, podría mostrarse un formulario de pedido (no implementado aquí)
    return render_template('order.html')

@app.route('/admin')
def admin():
    # Vista administrativa básica (solo accesible por usuarios admin)
    if not session.get('is_admin'):
        flash('Acceso denegado: requiere privilegios de administrador.', 'error')
        return redirect(url_for('login'))
    # Ejemplo: mostrar una plantilla de administrador
    return render_template('admin.html')

if __name__ == '__main__':
    # Ejecuta la aplicación en modo debug para desarrollo
    app.run(debug=True)
