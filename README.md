<!--
  README para o repositório de DISTRIBUIÇÃO (rplinfo/optimization-tools-pro),
  que contém apenas as versões compiladas. Copie este conteúdo para o README.md
  desse repo. Não faz parte do repositório de código.
-->
<div align="center">

# ⚡ Optimization Tools Pro

**Central para otimizar, limpar e reparar o Windows 10 e 11.**
Em português (Portugal e Brasil), English e Español. Sem recolha de dados.

[![Transferir](https://img.shields.io/github/v/release/rplinfo/optimization-tools-pro?label=Transferir)](https://github.com/rplinfo/optimization-tools-pro/releases/latest)

</div>

---

## Português

### Transferir e abrir

1. Vá a [Releases](https://github.com/rplinfo/optimization-tools-pro/releases/latest)
   e descarregue **`OptimizationToolsPro.exe`**.
2. Abra o ficheiro. Ele pede privilégios de administrador (necessário para a maioria
   das funções).

> O Windows pode mostrar **"O Windows protegeu o computador"** por o executável não ter
> uma assinatura digital paga: **Mais informações → Executar mesmo assim**.

**Requisitos:** Windows 10 1809+ ou Windows 11, 64 bits. Não é preciso instalar nada —
é um único `.exe` e o .NET Framework 4.7.2 que ele usa já vem com o Windows.

### Verificar o download (opcional)

Cada versão traz um `SHA256SUMS`. Para confirmar que o ficheiro não foi alterado:

```powershell
Get-FileHash .\OptimizationToolsPro.exe -Algorithm SHA256
```

O valor tem de coincidir com o que está no `SHA256SUMS` da mesma versão.

### O que faz

| Área | Funções |
|---|---|
| **Painel** | Análise rápida (só leitura) com nota de saúde 0–100 e "o que merece atenção". |
| **Limpeza** | Temporários, caches do Windows Update e da Otimização da Entrega, navegadores, Reciclagem, componentes antigos (DISM). |
| **Ajustes do Windows** | 51 ajustes reversíveis em 9 categorias, cada um com nível de risco e estado atual. |
| **Arranque** | Programas que abrem com o Windows, com classificação e tempos de arranque. |
| **Programas** | Instalar com o winget (kits ou pesquisa livre) e atualizar programas. |
| **Apps do Windows** | Remover apps pré-instaladas, com selos "pode remover / opcional / não remova". |
| **Meu PC** | Hardware, saúde dos discos (S.M.A.R.T.), otimização, bateria e requisitos do Windows 11. |
| **Internet e DNS** | Diagnóstico de rede, velocidade, comparação de DNS e troca reversível. |
| **Reparar** | Hora, DISM, SFC, chkdsk, WMI, cache de ícones, pilha de rede, Windows Update. |
| **Restauro e Desfazer** | Pontos de restauro e **Central Desfazer**: cada alteração pode ser revertida. |

### Segurança

- Ponto de restauro automático antes de alterações (desligável).
- Todas as alterações ficam num diário e podem ser revertidas na **Central Desfazer**.
- **Nunca** desliga Windows Defender, Firewall, UAC, SmartScreen, Windows Update ou a Store.
- Sem telemetria. A rede só é usada para winget/Store, teste de velocidade, hora e verificação de versão.

---

## English

**Hub to optimize, clean and repair Windows 10 and 11.** Portuguese (PT/BR), English
and Spanish. No data collection.

Download **`OptimizationToolsPro.exe`** from
[Releases](https://github.com/rplinfo/optimization-tools-pro/releases/latest) and open
it (it requests administrator rights). No install needed — a single `.exe`; the .NET
Framework 4.7.2 it uses ships with Windows. Requires Windows 10 1809+ or Windows 11,
64-bit. Windows SmartScreen may warn because the executable is not signed with a paid
certificate: **More info → Run anyway**.

Features: health-score dashboard, cleanup, 51 reversible Windows tweaks, startup
manager, winget installer/updater, preinstalled app removal, hardware/disk/battery
info, Windows 11 readiness, network and DNS diagnostics, Windows repair, restore points
and an **Undo Center**. It never disables Defender, Firewall, UAC, SmartScreen, Windows
Update or the Store.

## Licença / License

Software proprietário. Todos os direitos reservados © rplinfo.
Proprietary software. All rights reserved © rplinfo.
