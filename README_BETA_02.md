# BATTLE ROYALE MOBILE — BETA 0.2 (gráficos escaláveis)

Este é um pacote de scripts e configuração para um protótipo Unity. Ele melhora a apresentação com
iluminação, céu/fog, sombras e presets gráficos, mas **não inclui modelos 3D profissionais,
texturas comerciais, animações ou um APK pronto**. Para alcançar qualidade visual comparável a
jogos comerciais, ainda será necessário adicionar assets 3D de alta qualidade, animações,
materiais e fazer otimização/testes.

## Compatibilidade recomendada
- Unity 2022.3 LTS ou mais recente.
- Projeto 3D; URP é recomendado para Android.
- Instale o pacote Universal RP pelo Package Manager se for usar URP.
- Copie `Assets/Scripts` para o projeto Unity.

## Como usar
1. Abra o projeto Unity e importe os scripts.
2. Crie um objeto vazio `GraphicsManager` e adicione `MobileGraphicsBootstrap`.
3. Escolha o preset `Auto` para selecionar uma qualidade com base no hardware, ou force `Low`,
   `Balanced` ou `High` no Inspector.
4. Adicione `EnvironmentLighting` a um objeto vazio e configure o Directional Light da cena.
5. Use materiais PBR simples, modelos otimizados e LOD Groups nos objetos 3D.
6. Para Android, teste cada preset em aparelhos reais. Não use sombras em alta resolução em
   celulares de entrada.

## Presets
- Low: sem sombras em tempo real, render scale menor, efeitos mínimos.
- Balanced: sombras moderadas e render scale intermediário.
- High: sombras e render scale maiores para aparelhos compatíveis.

## Importante
Os scripts de qualidade não transformam primitivas em modelos realistas. A aparência final depende
dos modelos, texturas, materiais, animações, iluminação e da cena que forem adicionados.
O projeto continua offline e não contém multiplayer, matchmaking ou serviços online.
