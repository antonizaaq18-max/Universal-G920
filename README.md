# 🏎️ Universal G920

**Aplicativo de mapeamento, configuração e diagnóstico do Logitech G920 para Windows.**

O Universal G920 permite personalizar os controles físicos do volante Logitech G920 e direcionar suas entradas para um controle Xbox 360 virtual ou para o teclado do Windows.

**Versão atual: 1.0.0**

---

## 🎮 Recursos

- **Mapeamento visual:** configuração dos botões físicos do Logitech G920.
- **Volante:** leitura e configuração do eixo de direção.
- **Pedais:** acelerador, freio e embreagem com monitoramento individual.
- **Câmbio H:** configuração das seis marchas e da marcha à ré.
- **POV:** configuração das direções do controle.
- **Controle Xbox virtual:** conversão das entradas para XInput utilizando ViGEmBus.
- **Teclado virtual:** associação dos controles físicos a teclas do Windows.
- **Sensibilidade:** ajustes de resposta dos eixos.
- **Faixa de operação:** configuração do ângulo utilizado na saída virtual.
- **Force Feedback simulado:** efeitos independentes de Spring (retorno ao centro) e Damper (resistência ao movimento).

## 🖥️ Compatibilidade

- Windows 10 e Windows 11.
- Sistema de 64 bits (x64).
- Logitech G920 Driving Force.
- Logitech G HUB recomendado.

## 📦 Instalação

1. Acesse a página de [Releases](https://github.com/antonizaaq18-max/Universal-G920/releases).
2. Baixe `UniversalG920_Setup_1.0.0.exe`.
3. Execute o instalador.
4. Siga as instruções na tela.
5. Conecte o Logitech G920 ao computador.
6. Abra o Universal G920 e configure seus controles.

**Controle Xbox virtual:** para utilizar essa função, é necessário ter o ViGEmBus instalado.

## ⚙️ Como utilizar

1. Abra a aba **Conectar** e selecione o Logitech G920.
2. Entre na aba **Volante** para configurar os botões, pedais, câmbio e direções.
3. Acesse **Configuração** para ajustar os parâmetros disponíveis.
4. Entre em **Controles Virtuais** para ativar as saídas desejadas.
5. Utilize o monitor em tempo real para conferir as entradas físicas.

## 🔧 Tecnologias

- C#
- WPF
- .NET 8
- DirectInput
- ViGEmBus
- Logitech Steering Wheel SDK

## 📌 Versão 1.0.0

Primeira versão pública do Universal G920.

Inclui a interface visual, mapeamento manual, saídas virtuais para Xbox e teclado, ajustes de sensibilidade e efeitos Spring e Damper.

## ⚠️ Observações

- O Logitech G HUB é recomendado para reconhecimento e gerenciamento do volante.
- O ViGEmBus é necessário para criar o controle Xbox virtual.
- O Force Feedback simulado pelo aplicativo utiliza efeitos próprios de Spring e Damper. A transmissão de efeitos de vibração enviados por jogos não está implementada nesta versão.
- O funcionamento pode variar conforme os drivers, jogos e configurações do computador.

## 👨‍💻 Desenvolvedor

**antonizaaq18-max**

Projeto: [Universal G920](https://github.com/antonizaaq18-max/Universal-G920)

Downloads: [Versões disponíveis](https://github.com/antonizaaq18-max/Universal-G920/releases)
