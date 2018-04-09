# Restrições da Plataforma  
  
## 1. Introdução  
  
A partir dos requisitos levantados para o sistema, dos objetivos de usabilidade, e com base no foco em interfaces, chegou-se à conclusão de que a utilização de uma plataforma web é a escolha ideal para o projeto.  
  
A partir da plataforma web selecionada, será possível utilizar frameworks que oferecem suporte às necessidades de usabilidade (e.g. Angular 5, Vue.js). Além disso, alguns dos frameworks existentes permitem a aplicação híbrida de aplicativos mobile para as plataformas Android e iOS.  
  
Pensando nas restrições do ambiente dos usuários, tais como a falta de uma conexão estável com a internet, serão utilizados os Progressive Web Apps¹. Trata-se de sites que não requerem instalação no dispositivo e possuem otimização para o funcionamento em redes instáveis e offline, e que recentemente receberam suporte ao iOS 11.3².  
  
## 2. Plataforma Escolhida  
  
* Progressive Web Apps  
  
## 3. Alcance da Escolha  
  
* O principal foco é em dispositivos mobile, já que estão presentes com a maioria dos usuários. Porém, como também existem usuários que preferem ou necessitam utilizar um outro dispositivo com suporte a um navegador, o sistema também trará suporte a esses dispositivos.  
    * Logo, smartphones em primeiro lugar e depois dispositivos desktop. 
   
* Supõe-se que os sistemas que utilizarão o sistema possuem baixo desempenho e uma conexão com a internet que não é de qualidade (Em questões de estabilidade e taxa de download/upload)  
    * Como framework CSS, foi escolhido o [Miligram](https://milligram.io/). Esse framework possui a maioria das funcionalidades CSS desejadas para o sistema, tais como botões e responsividade, além de ser extremamente leve para ser carregado em um dispositivo com baixo desempenho e conexão ruim com a internet.  
    * Não é necessário a instalação do framework pelo usuário, já que ele é carregado juntamente com o HTML do sistema.  
  
## 4. Requisitos da Plataforma  
  
* A documentação da API dos Progressive Web Apps pede pelo menos o uso do Chromium 42³.  
* Não é necessário a instalação de nenhum plugin ou “helpers” para a utilização do sistema, já que todo o suporte para o sistema é dado pela base do navegador, no caso, o Chromium.  
* Requisitos mobile:  
    * Para dispositivos iOS: Requer um dispositivo com o sistema operacional iOS na versão 10.0 ou superior⁴.  
        * Dispositivos com sistema operacional inferior ao iOS 11.3 não possuem suporte para progressive web apps. Nestes dispositivos, o sistema irá funcionar como um site comum.  
    * Para dispositivos Android: Requer um dispositivo com o sistema com o sistema operacional Android na versão 4.4 (Chrome Web-View) ou superior⁵.  
  
* Requisitos desktop:  
    * Para Windows: Windows 7 ou superior; processador com suporte à instruções SSE2  
    * Para Mac: Yosemite Os 10.10 ou superior  
    * Para distribuições linux baseados no Debian: Base Debian 8 ou superior; processador com suporte a instruções SSE2.  
  
## 5. Restrições  
  
* Tamanhos de tela:  
    * Possui a orientação do framework CSS Milligram, que são baseados na largura da tela, como:  
        * 1920px - Desktop  
        * 640px - Mobile  
  
* Velocidade de transmissão de dados, em média:  
    * Download: 1,90 Mbps  
    * Upload: 1,29 Mbps  
    * Medido com o aplicativo Speedtest 4.0.4.39328 no dia 21/03/2018  
  
* Restrições do navegador:  
    * As restrições do Chromium são poucas, pois ele suporta a maioria das funcionalidade de design oferecidas pelo HTML5 e CSS3.  
    * As funcionalidades que não estão disponíveis são funcionalidades que estão em desenvolvimento e/ou que estão sendo implementadas no Chromium Beta.  
  
## 6. Referências  
  
¹ “**Seu primeiro Progressive Web App | Web**”. Google Developers. Acessado 9 de abril de 2018. https://developers.google.com/web/fundamentals/codelabs/your-first-pwapp/?hl=pt-br.  
  
² Firtman, Maximiliano. “**Progressive Web Apps on iOS are here**”. Maximiliano Firtman (blog), 30 de março de 2018. https://medium.com/@firt/progressive-web-apps-on-ios-are-here-d00430dee3a7.  
  
³ “**Chromium Blog: Chrome 42 Beta: Push Notifications, Promoting Add to Home Screen and ES6 Classes**”. Acessado 9 de abril de 2018. https://blog.chromium.org/2015/03/chrome-42-beta-push-notifications_12.html.  
  
⁴ **App store**. Acessado 9 de abril de 2018. https://itunes.apple.com/br/app/google-chrome/id535886823.  
  
⁵ “**FAQ - Google Chrome**”. Acessado 9 de abril de 2018. https://developer.chrome.com/multidevice/faq.





