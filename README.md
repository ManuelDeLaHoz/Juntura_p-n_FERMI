# Juntura p-n: diagrama de bandas paso a paso

Simulador web interactivo para entender la **juntura p-n** a partir de su **diagrama de bandas de energía**. Explica por qué el nivel de Fermi crea una barrera de potencial, por qué el diodo conduce en un solo sentido y por qué un **LED emite luz**.

**▶ Demo en línea:** https://manueldelahoz.github.io/Juntura_p-n_FERMI/

![Captura del simulador en emisión LED (0.9 V)](docs/captura.png)

## Cómo funciona

### 1. Introducción guiada
Antes del simulador, una explicación de 9 pasos construye el diagrama por partes. En cada paso, el elemento nuevo **brilla** en el diagrama:

1. Regiones p y n.
2. Zona de deplexión, con los iones fijos (⊖ en p, ⊕ en n) y el campo eléctrico ℰ.
3. Bandas de conducción (E<sub>c</sub>) y de valencia (E<sub>v</sub>), y el bandgap E<sub>g</sub>.
4. Nivel de Fermi: una sola línea horizontal en equilibrio.
5. Barrera de potencial qV<sub>bi</sub>.
6. Voltaje directo: la barrera baja a q(V<sub>bi</sub> − V) y el nivel de Fermi se separa en E<sub>Fn</sub> y E<sub>Fp</sub>.
7. Recombinación: el electrón cae de E<sub>c</sub> a E<sub>v</sub> y emite un fotón con hν ≈ E<sub>g</sub>.

Se puede avanzar y retroceder con los botones, saltar directo al simulador o volver a la explicación en cualquier momento.

### 2. Simulador
- **Voltaje aplicado** de −1 V (inversa) a +1.1 V (directa), con un deslizador o con cuatro casos de estudio: inversa, equilibrio, baja inyección y emisión LED.
- **Diagrama de bandas en vivo:**
  - Las bandas se curvan en la zona de deplexión.
  - La zona de deplexión se angosta en directa y se ensancha en inversa (W ∝ √(V<sub>bi</sub> − V)).
  - Se muestran los cuasi-niveles de Fermi y las flechas con la altura de la barrera y la separación qV.
- **Portadores:**
  - Electrones mayoritarios en el lado n y huecos mayoritarios en el lado p.
  - En directa, se inyectan portadores que suben la barrera, se recombinan y emiten fotones.
  - En inversa, solo se ve la pequeña corriente de saturación de los portadores minoritarios.
- **Curva I–V** con el punto de operación, y los valores de la barrera, de E<sub>Fn</sub> − E<sub>Fp</sub> y del ancho de deplexión.

## Modelo físico (valores didácticos)

| Magnitud | Valor |
|---|---|
| Bandgap E<sub>g</sub> | 1.42 eV (tipo GaAs, ≈ 870 nm) |
| Potencial de contacto V<sub>bi</sub> | 1.2 V |
| Barrera | q(V<sub>bi</sub> − V) |
| Separación de los cuasi-niveles | E<sub>Fn</sub> − E<sub>Fp</sub> = qV |
| Ancho de deplexión | W = W<sub>0</sub> √((V<sub>bi</sub> − V)/V<sub>bi</sub>) |
| Corriente | I = I<sub>s</sub>(e<sup>V/V<sub>0</sub></sup> − 1), en escala didáctica |

Simplificaciones:
- El perfil de bandas en la zona de deplexión son dos parábolas, como en una juntura abrupta con dopaje simétrico.
- Los cuasi-niveles de Fermi se juntan de forma exponencial en una longitud de difusión.
- La corriente está escalada para que la curva I–V se vea bien. No representa un dispositivo real.

## Cómo usarlo

### En línea
Abre la [demo en GitHub Pages](https://manueldelahoz.github.io/Juntura_p-n_FERMI/).

### En local
```bash
git clone https://github.com/ManuelDeLaHoz/Juntura_p-n_FERMI.git
cd Juntura_p-n_FERMI
# Abre index.html con doble clic, o sirve la carpeta:
python -m http.server 8000   # y visita http://localhost:8000
```

No tiene dependencias: es un único archivo HTML que funciona sin internet. También se adapta al celular: el diagrama queda fijo arriba y los controles se desplazan debajo.

### Publicar en GitHub Pages
1. En el repositorio, ve a **Settings → Pages**.
2. En *Build and deployment*, elige **Source: Deploy from a branch**, la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
3. Tras uno o dos minutos el sitio queda disponible en la URL de la demo.

## Licencia

Distribuido bajo la licencia MIT. Consulta [`LICENSE`](LICENSE).
