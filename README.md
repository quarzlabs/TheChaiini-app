<p align="center">
  <img src="assets/banner.png" alt="TheChaiini: el árbol de tu partida, en tu ordenador" width="100%">
</p>

<p align="center">
  <a href="https://www.thechaiini.com/api/descargar"><img alt="Descargar para Windows" src="https://img.shields.io/badge/Descargar-Windows-7A1F4E?style=for-the-badge&logo=windows&logoColor=white"></a>
  <a href="https://www.thechaiini.com"><img alt="Web" src="https://img.shields.io/badge/thechaiini.com-B9A6FF?style=for-the-badge&logoColor=2A0E1F"></a>
</p>

<p align="center">
  <img alt="Versión" src="https://img.shields.io/github/v/release/quarzlabs/TheChaiini-app?label=versi%C3%B3n&color=7C5CD6">
  <img alt="Windows 10 y 11" src="https://img.shields.io/badge/Windows-10%20%C2%B7%2011-2A0E1F">
  <img alt="Sin conexión" src="https://img.shields.io/badge/funciona-sin%20conexi%C3%B3n-6B5161">
</p>

# TheChaiini para escritorio

**TheChaiini** reúne a tus Sims, sus familias y cada capítulo de su historia. La app de escritorio lee tu partida de Los Sims 4 **en tu ordenador** y te muestra el árbol de toda la familia, las fichas de cada Sim y lo que ha cambiado desde la última vez que jugaste.

Tu partida no sale de tu PC: no se sube a ningún sitio y la app funciona sin conexión.

<p align="center">
  <img src="assets/captura-bienvenida.png" alt="Pantalla de bienvenida de la app TheChaiini" width="90%">
</p>

## Qué puedes hacer

| | |
|---|---|
| 🌳 **Árbol visual** | De bisabuelos a bisnietos, con parejas, hijos y retratos. Busca a un Sim, salta a otra familia o vuelve atrás. |
| 🪪 **Fichas completas** | Rasgos, gustos y aversiones, carrera y nivel, habilidades, aspiración, dónde viven y sus fondos, con los nombres en el idioma de tu juego. |
| 🕰️ **Historial** | Quién llega, quién ya no está, cambios de etapa, mudanzas, ascensos y habilidades que suben. Detecta «Guardar como» y vueltas atrás *(completo en Élite)*. |
| 💞 **Relaciones** | Amistad y romance con todo el mundo, también con las mascotas *(Élite)*. |
| 📸 **Fotos** | La foto oficial de las familias prediseñadas, los retratos que ya guarda tu juego o la foto que elijas tú. |
| 📝 **Notas** | Apunta la historia de cada Sim. Se guardan en tu ordenador. |
| ⬆️ **Subir a la web** | Si quieres, comparte una familia en tu universo de thechaiini.com, sin duplicar a nadie. |

<p align="center">
  <img src="assets/mapa-familiar.png" alt="La exploradora de TheChaiini junto a un mapa familiar" width="48%">
  <img src="assets/privacidad.png" alt="La exploradora de TheChaiini acompaña a una jugadora con su árbol en el ordenador" width="48%">
</p>

## Descargar e instalar

1. Descárgala desde **[thechaiini.com](https://www.thechaiini.com/api/descargar)** o desde **[Releases](https://github.com/quarzlabs/TheChaiini-app/releases/latest)**: es el archivo `TheChaiini-<versión>-instalador.exe`.
2. Ábrelo y sigue el asistente: eliges la carpeta y si quieres acceso en el escritorio.
3. Entra con tu cuenta de TheChaiini. Te llegará un código de 6 dígitos por correo.
4. La app encuentra tu juego y tus partidas (Steam, EA app u Origin). Si los tienes en otro sitio, puedes elegirlos a mano.

> [!NOTE]
> **El instalador está firmado** por David Blanco con un certificado de firma de código de Certum. Si quieres, comprueba también la huella como se explica abajo.

### Requisitos

- Windows 10 u 11 de 64 bits.
- Los Sims 4 instalado en el mismo ordenador. La app lee los textos y las fotos de tu propio juego; no trae nada de EA.
- Una cuenta de TheChaiini. Sin plan tienes la versión gratis (una partida, su árbol y las fichas básicas); con **Pro**, **Élite** o **Fundador**, todo lo demás ([planes](https://www.thechaiini.com/es/planes)).

## Comprobar la descarga (SHA-256)

Cada versión publica la huella SHA-256 de su instalador, en las notas de la versión y en el archivo `.sha256`. Para comprobarla, abre PowerShell en la carpeta de la descarga:

```powershell
Get-FileHash .\TheChaiini-0.5.4-instalador.exe -Algorithm SHA256
```

El resultado debe coincidir **exactamente** con el publicado. Si no coincide, no lo instales y escríbenos.

## Planes

| | Pro | Élite |
|---|:---:|:---:|
| Importar tu familia desde la partida | ✅ | ✅ |
| Árbol, fichas y notas | ✅ | ✅ |
| La partida entera, con todos los hogares | — | ✅ |
| Relaciones con todo el mundo | — | ✅ |
| Historial completo entre lecturas | — | ✅ |
| Importación automática al guardar | — | ✅ |

Todo lo de la web es gratis. Precios y detalles en **[thechaiini.com/es/planes](https://www.thechaiini.com/es/planes)**.

## Privacidad

- La partida se lee y se guarda **solo en tu ordenador** (`%APPDATA%\TheChaiini`).
- La app solo se conecta para comprobar tu cuenta. Después funciona sin conexión hasta 30 días.
- Solo se sube a la web lo que tú decides subir.

## Preguntas frecuentes

<details>
<summary><b>¿Modifica mi partida?</b></summary>

No. La app solo lee tus partidas guardadas y nunca escribe en ellas.
</details>

<details>
<summary><b>¿Funciona con mods?</b></summary>

Sí. Los Sims internos que crean algunos mods se ocultan para no ensuciar el árbol.
</details>

<details>
<summary><b>¿Dónde está el código?</b></summary>

El código de la app es privado. Aquí se publican el instalador, sus huellas y las notas de cada versión.
</details>

<details>
<summary><b>He encontrado un error</b></summary>

Abre un [issue](https://github.com/quarzlabs/TheChaiini-app/issues) o escríbenos desde [thechaiini.com/es/contacto](https://www.thechaiini.com/es/contacto). No adjuntes tu partida si no te la pedimos.
</details>

## Historial de versiones

Consulta [CHANGELOG.md](CHANGELOG.md).

---

<p align="center">
  <img src="assets/icono.png" alt="" width="64"><br>
  <sub>TheChaiini es un proyecto de fans, sin relación con Electronic Arts ni Maxis. Los Sims y The Sims son marcas de Electronic Arts Inc.</sub>
</p>
