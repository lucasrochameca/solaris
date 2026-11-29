# Solaris — Rastreador solar 3D

**[Abrir o Solaris no GitHub Pages](https://lucasrochameca.github.io/solaris/)**

Simulador do projeto Solaris, do CEEP Maringá. O ambiente em blocos usa a geometria do protótipo montado no Blender, com dois eixos independentes.

## Equipe

- Lucas Eduardo Trentini Rocha — 1º Mecatrônica A
- Derick Garcia Pinheiro de Farias — 1º DS A
- Juan Carli da Silva de Oliveira — 1º DS A

## Abrir localmente

Com Python instalado, execute o comando abaixo na pasta que contém este arquivo. Depois acesse `http://localhost:8000` no navegador.

```sh
python -m http.server 8000 --directory docs
```

Para hospedar o simulador, configure o GitHub Pages para publicar a pasta `/docs` da branch `main`. A cena 3D requer WebGL 2. A interface e as leituras solares também funcionam sem a cena 3D.

## Simulação

- O simulador abre em Tempo real, com o relógio do dispositivo convertido para UTC−3. O modo Manual permite escolher a data e a hora. Os cálculos usam as coordenadas −23,4037081°, −51,9822844°.
- O modo Arduino mantém a tolerância de 35, o passo de 1°, a posição inicial de 90°/45°, o intervalo de 100 ms em tempo real e os cursos de 0–180° e 0–90° do sketch. As leituras de A0 a A3 são simuladas.
- O modo Base 360° usa a mesma comparação dos sensores com a base circular. Na montagem virtual, o comando de 90° da base corresponde ao norte. A inclinação indica a elevação da normal da placa.
- A montagem revisada no Blender foi exportada em `docs/assets/cad/solaris-montado.glb`. O pivô da placa está centrado no pino reposicionado pelo usuário.
- A placa na cena tem um limite inferior de 19° de elevação para manter a folga com a base. `MIN_PANEL_ELEVATION`, em `docs/tracker.js`, define esse limite. As entradas LDR virtuais do Arduino usam a inclinação efetiva, e o painel de servomotores mostra os dois ângulos quando o limite atua.

## Curso de inclinação

Na montagem revisada, a borda da placa encontra a base a cerca de 18,59° de elevação, e as torres encontram a treliça em torno de 102,74° no sentido oposto. A faixa de 19° a 90° usada no simulador corresponde a 71° de inclinação para baixo a partir da posição horizontal. A medição incluiu o corpo rígido do SG90 e amostrou o giro da base a cada 5°.

Com acoplamento direto de 1:1 e `write(90)` calibrado para a posição horizontal, a faixa de comandos correspondente é de 19° a 90°. O comando físico depende da montagem do braço e do sentido de giro do servo.

O cálculo solar segue o método NOAA/Meeus. Consulte os [detalhes do cálculo solar da NOAA](https://www.gml.noaa.gov/grad/solcalc/calcdetails.html).
