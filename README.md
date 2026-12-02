# Modulacion_AM_Python
actividad 4 señales y sistemas
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from IPython.display import HTML

# Estética en fondo blanco y tonos pastel
plt.rcParams['figure.facecolor'] = 'white'
plt.rcParams['axes.facecolor'] = '#FFF9FB'
plt.rcParams['axes.edgecolor'] = '#D8B4C2'
plt.rcParams['grid.color'] = '#F2DCE4'

# ==============================================================================
# PARÁMETROS DE LA SEÑAL
# ==============================================================================
fs = 2000          # Frecuencia de muestreo (Hz)
T = 0.4            # Ventana de tiempo visible (0.4 s)
t = np.linspace(0, T, int(fs * T), endpoint=False)

fm = 5             # Frecuencia del mensaje (5 Hz)
fc = 60            # Frecuencia de la portadora (60 Hz para que se aprecie fluido)
mu = 0.7           # Índice de modulación

# ==============================================================================
# CONFIGURACIÓN DE LA FIGURA ANIMADA
# ==============================================================================
fig, (ax1, ax2, ax3) = plt.subplots(3, 1, figsize=(9, 7), sharex=True)
fig.subplots_adjust(hspace=0.45)

# Líneas vacías que se actualizarán en cada cuadro
linea_msg, = ax1.plot([], [], color='#E07A9F', linewidth=2, label='Mensaje m(t) - 5 Hz')
linea_am,  = ax2.plot([], [], color='#B565A7', linewidth=1.3, label='Señal AM modulada (μ = 0.7)')
linea_env, = ax2.plot([], [], '--', color='#E07A9F', linewidth=1.2, label='Envolvente')
linea_rui, = ax3.plot([], [], color='#7F95D1', linewidth=1.1, label='AM con Ruido (AWGN)')

# Títulos y límites fijos
ax1.set_title('1. Señal de Entrada (Mensaje)', fontsize=11, fontweight='bold')
ax1.set_ylim(-1.3, 1.3)
ax1.set_ylabel('Amplitud')
ax1.grid(True, linestyle='--')
ax1.legend(loc='upper right')

ax2.set_title('2. Señal Modulada en Amplitud (AM)', fontsize=11, fontweight='bold')
ax2.set_ylim(-2.0, 2.0)
ax2.set_ylabel('Amplitud')
ax2.grid(True, linestyle='--')
ax2.legend(loc='upper right')

ax3.set_title('3. Señal AM con Ruido en el Canal', fontsize=11, fontweight='bold')
ax3.set_ylim(-2.5, 2.5)
ax3.set_xlabel('Tiempo (s)')
ax3.set_ylabel('Amplitud')
ax3.grid(True, linestyle='--')
ax3.legend(loc='upper right')

ax3.set_xlim(0, T)

# ==============================================================================
# FUNCIÓN DE ANIMACIÓN (DESPLAZAMIENTO DE FASE)
# ==============================================================================
def actualizar(frame):
    desfase = frame * 0.015  # Velocidad del movimiento
    
    # Señales desplazadas en el tiempo
    msg = np.cos(2 * np.pi * fm * (t + desfase))
    portadora = np.cos(2 * np.pi * fc * (t + desfase))
    am = (1 + mu * msg) * portadora
    
    # Ruido dinámico que cambia en cada cuadro
    ruido = np.random.normal(0, 0.25, len(t))
    am_ruido = am + ruido

    # Actualizar datos en las gráficas
    linea_msg.set_data(t, msg)
    linea_am.set_data(t, am)
    linea_env.set_data(t, 1 + mu * msg)
    linea_rui.set_data(t, am_ruido)
    
    return linea_msg, linea_am, linea_env, linea_rui

# Crear animación (60 cuadros, 50 ms entre cuadros)
ani = FuncAnimation(fig, actualizar, frames=60, interval=50, blit=True)

# Guardar también como GIF por si lo quieres insertar en Canva o PowerPoint
ani.save('animacion_am.gif', writer='pillow', fps=20)

plt.close()  # Evita que salga una imagen estática extra

# Mostrar el reproductor interactivo en Colab
HTML(ani.to_jshtml())
