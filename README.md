# TimeStamp Cam — Estilo Timemark

Câmera com carimbo de tempo + GPS + endereço para uso diário (obras, entregas, vistorias, ronda, etc.).

## O que tem (parecido com Timemark)

- **Interface de câmera** (abre direto na câmera)
- Carimbo **ao vivo** na tela (hora, data, coordenadas, endereço)
- Carimbo **queimado** na foto (não dá para remover depois)
- Modo **Foto** e **Vídeo**
- Nota rápida
- Endereço automático (quando tem internet)
- Histórico com compartilhar / excluir / exportar
- Funciona offline (exceto o endereço)
- Pode ser instalado como app (PWA)

## Como usar agora

1. Extraia o zip
2. Abra o `index.html` no **Chrome** do celular
3. Permita **Câmera** e **Localização**
4. (Recomendado) Menu do Chrome → **Adicionar à tela inicial** / **Instalar app**

## Gerar APK (Android)

### Método mais fácil e recomendado

1. Coloque os arquivos em um site (GitHub Pages, Netlify, Vercel, Cloudflare Pages...)
2. Acesse **https://www.pwabuilder.com**
3. Cole a URL do seu app
4. Clique em **Package for stores** → **Android**
5. Baixe o **APK** (ou o pacote para Google Play)

### Alternativa profissional (Capacitor)

Se quiser um APK mais “nativo”:
- Use Capacitor + Android Studio
- Eu posso te passar o passo a passo se precisar

## Limitações vs Timemark oficial

- Não tem verificação anti-fraude em servidor (Photo Code)
- Vídeo não grava o carimbo “queimado” frame a frame (só a foto tem o carimbo permanente)
- Endereço depende de internet (Nominatim / OpenStreetMap)

Para a maioria dos usos do dia a dia (comprovante de visita, entrega, obra, ronda) essa versão já resolve muito bem.
