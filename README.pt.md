English: [README.md](README.md)

<p align="center"><img src="docs/assets/logo.svg" width="96" alt="Logótipo do Almighty Power Panel"></p>

# Almighty Power Panel

**Vigiar uma UPS e desligar o Windows em segurança numa falha de energia.**

A aplicação lê a UPS e aplica regras locais. Os dados ficam no computador.

Windows 10/11 · Sem conta, sem nuvem · Sem telemetria

## Capturas de ecrã

![Estado](docs/screenshots/pt/status.png)
![Em bateria](docs/screenshots/pt/on-battery-dark.png)
![Definições](docs/screenshots/pt/settings.png)
![Monitorização](docs/screenshots/pt/monitoring.png)

## O que resolve

Um computador ligado a uma UPS continua a desligar-se de repente quando a bateria esgota, muitas vezes sem ninguém dar por isso. O Power Panel avisa, encerra o Windows a tempo e regista o histórico.

## Como funciona

1. **Leitura.** A UPS é lida em permanência.
2. **Regras.** Cada regra define o que fazer e quando.
3. **Encerramento.** O Windows fecha de forma controlada quando a bateria está fraca ou a UPS deixa de responder em bateria.
4. **Histórico.** Os eventos são guardados localmente.

## Funcionalidades

- **Desligar em segurança.** Antes de a bateria se esgotar.
- **Um só esquema.** Rede elétrica, UPS, computador, autonomia, energia e custo.
- **Notificações.** Email ou HTTP/API, com atraso e limite de envios.
- **Muitos modelos.** USB HID, série (Megatec/Q1, APC Smart), SNMP e NUT.
- **Histórico local.** Eventos e consumo.
- **Confortável.** Tema claro e escuro, nítido com escala.

## Privacidade e dados

- Os dados ficam no computador; as palavras-passe e os tokens ficam cifrados pelo Windows (DPAPI).
- Ligações: a UPS, os serviços configurados e o GitHub para as atualizações.
- Um relatório de problema só sai a pedido.
- Por defeito, as versões novas são instaladas automaticamente (procura diária; soma e assinatura verificadas; nunca com a UPS em bateria). Sem cookies; sem token, salvo se existir um guardado. Desligar: **Sobre > Procura automática**.

## Idiomas

A interface está em ficheiros de idioma simples. É possível adicionar um idioma em falta sem alterar a aplicação. Estão incluídos seis. Ver [Adicionar um idioma](docs/manual.pt.md#adicionar-um-idioma).

## Obter

- Transferir `AlmightyPowerPanel-<version>.exe` da [última versão](https://github.com/pmsnascimento/almighty-power-panel/releases/latest). Não são necessários direitos de administrador.
- Manual: [Português](docs/manual.pt.md) · [English](docs/manual.md)
- Início rápido: executar o ficheiro, ligar a UPS e usar **Testar ligação** em **Definições > Ligação à UPS**.

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](LICENSE).

## Detalhes técnicos

C# · .NET Framework · WinForms · DPAPI · USB HID · Série · SNMP · NUT
