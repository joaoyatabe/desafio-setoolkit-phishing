# desafio-setoolkit-phishing
# Simulação de Phishing com SEToolkit (Kali Linux)

Projeto desenvolvido como parte do desafio prático de Cibersegurança da **DIO (Digital Innovation One)**. O objetivo deste laboratório é aplicar na prática os conceitos de engenharia social por meio da clonagem de páginas web em um **ambiente controlado e isolado** (máquina virtual local), documentando o funcionamento do ataque.
---

## Ferramentas Utilizadas

* **Kali Linux** — Sistema operacional utilizado no ambiente de laboratório virtualizado.
* **Social-Engineer Toolkit (`setoolkit`)** — Framework voltado para testes de engenharia social.
* **Utilitários de rede (`ifconfig`)** — Identificação do endereço IP local da máquina virtual.

---

## Passo a Passo da Configuração no Laboratório
(VERFICAR SE A REDE ESTA EM DA VM "Bridge adapter")
1.
   ```bash
   sudo su
   ifconfig
2
 iniciar o setoolkit
 ir para o site cloner (1-2-3-2)
 usar o ip da maquina e colar no webattack a url do facebook(http://www.facebook.com)
3
 ir no browser 
 colocar a url do facebook 
 digitar email e senha
4 
 verificar o resultado 
