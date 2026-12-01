# Radar Acústico Direcional

Aplicação web em arquivo único ([`index.html`](index.html)) para auxiliar na localização direcional de fontes sonoras tonais (como alarmes e bipes intermitentes) utilizando o microfone e a bússola do celular.

**Acesso online (GitHub Pages):** https://steixeiradecarvalho.github.io/radaracustico/

## Recursos

- **Captura de Áudio Crua (Web Audio API):** desativa `echoCancellation`, `noiseSuppression` e `autoGainControl` para leitura mais fiel da intensidade sonora.
- **Analisador de Espectro (200 Hz – 6000 Hz):** visualização em tempo real via FFT, com seleção da frequência alvo por toque no gráfico, sliders ou botão **Detectar Pico**, além de ajuste de largura de banda (`±50 Hz` a `±500 Hz`) e indicador de *Peak Hold*.
- **Radar Polar 360°:** divide o entorno em 72 setores de 5°, registrando o pico de intensidade por direção usando a bússola do dispositivo (`DeviceOrientationEvent`) ou um **Modo Manual** de azimute.
- **Registro de Triangulação:** salva leituras nomeadas com azimute, frequência, intensidade e coordenadas GPS opcionais, com opção de copiar um resumo formatado para compartilhamento.

## Como usar

Como o acesso ao microfone (`getUserMedia`) e aos sensores de orientação exige contexto seguro, sirva o arquivo via **HTTPS** (por exemplo, GitHub Pages) ou **localhost**:

```bash
python3 -m http.server 8000
```

Depois, acesse `http://localhost:8000/` no navegador.

### Dicas de medição

1. **Direcionalidade:** acoplar um tubo de papelão (como um rolo de papel toalha) direcionado ao microfone ajuda a concentrar a captação em uma direção.
2. **Sintonia da frequência:** com o microfone ativo, use **Detectar Pico** (ou toque diretamente no pico do espectro) durante o ruído alvo.
3. **Varredura e triangulação:** gire lentamente em 360° e faça leituras em 2 ou 3 pontos diferentes para evitar confusão causada por ecos e reflexões em prédios.
