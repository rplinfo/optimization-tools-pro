<!--
  README para o repositório de DISTRIBUIÇÃO (rplinfo/optimization-tools-pro),
  que contém apenas as versões compiladas. Copie este conteúdo para o README.md
  desse repo. Não faz parte do repositório de código.
-->
<div align="center">

# Optimization Tools Pro

### Mede. Limpa. Repara.

O teu Windows 10 e 11 afinado por um instrumento que mostra o que vê &mdash;
e desfaz tudo o que faz. Sem recolha de dados.

Português (Portugal e Brasil) · English · Español

[![Última versão](https://img.shields.io/github/v/release/rplinfo/optimization-tools-pro?label=vers%C3%A3o&color=38D9C4)](https://github.com/rplinfo/optimization-tools-pro/releases/latest)

**[⤓ Transferir a última versão](https://github.com/rplinfo/optimization-tools-pro/releases/latest)**

<br>

<img src="assets/painel.png" alt="Painel do Optimization Tools Pro: nota de saúde 0–100 e o que merece atenção" width="820">

</div>

---

## Português

### O que faz

Abre, lê o estado do PC e dá-te uma nota de saúde de 0 a 100. A partir daí, cada
ação é uma medição com um botão &mdash; e tudo o que mexe fica registado para
poder ser revertido.

| Área | O que trata |
|---|---|
| **Painel** | Análise rápida só de leitura, nota de saúde 0&ndash;100 e o que merece atenção. |
| **Limpeza** | Temporários, cache do Windows Update e da Otimização da Entrega, navegadores, Reciclagem, componentes antigos (DISM). |
| **Ajustes do Windows** | 51 ajustes reversíveis em 9 categorias, cada um com nível de risco e estado atual. |
| **Arranque** | O que abre com o Windows, com classificação e tempos de arranque. |
| **Programas** | Instalar com o winget (kits ou pesquisa) e atualizar o que já tens. |
| **Apps do Windows** | Remover apps pré-instaladas, com selos "pode remover / opcional / não remova". |
| **Meu PC** | Hardware, saúde dos discos (S.M.A.R.T.), otimização, bateria e requisitos do Windows 11. |
| **Internet e DNS** | Diagnóstico de rede, velocidade, comparação de DNS e troca reversível. |
| **Reparar** | Hora, DISM, SFC, chkdsk, WMI, cache de ícones, pilha de rede, Windows Update. |
| **Restauro e Desfazer** | Pontos de restauro e Central Desfazer: cada alteração pode ser revertida. |

### Ecrãs

<p align="center">
  <img src="assets/limpeza.png" alt="Limpeza: cada item com explicação, tamanho e selo de recomendação" width="820">
  <br><br>
  <img src="assets/windows-11.png" alt="Requisitos do Windows 11 verificados item a item" width="820">
</p>

### Transferir e abrir

1. Descarrega **`OptimizationToolsPro.exe`** da [última versão](https://github.com/rplinfo/optimization-tools-pro/releases/latest).
2. Abre o ficheiro. Pede privilégios de administrador &mdash; a maioria das funções precisa deles.
3. Se o Windows mostrar **"O Windows protegeu o computador"** (o executável não tem assinatura digital paga): **Mais informações → Executar mesmo assim**.

Não há instalação: é um único `.exe`, e o .NET Framework 4.7.2 que ele usa já vem
com o Windows. Precisa de Windows 10 1809+ ou Windows 11, 64 bits.

### Confirmar o que transferiste

Cada versão traz um `SHA256SUMS`. Para confirmar que o ficheiro não foi alterado:

```powershell
Get-FileHash .\OptimizationToolsPro.exe -Algorithm SHA256
```

O valor tem de coincidir com o do `SHA256SUMS` da mesma versão.

### Porque é seguro

- Cria um ponto de restauro antes de alterar (podes desligar).
- Tudo o que muda fica num diário e volta atrás na Central Desfazer.
- **Nunca** desliga Windows Defender, Firewall, UAC, SmartScreen, Windows Update ou a Store.
- Sem telemetria. A rede serve só para winget/Store, teste de velocidade, hora e verificação de versão.

---

## English

### Measure. Clean. Repair.

Hub to tune Windows 10 and 11 with an instrument that shows what it sees &mdash; and
undoes everything it does. No data collection. Portuguese (PT/BR), English and Spanish.

Download **`OptimizationToolsPro.exe`** from the
[latest release](https://github.com/rplinfo/optimization-tools-pro/releases/latest) and
open it (it requests administrator rights). No install needed &mdash; a single `.exe`;
the .NET Framework 4.7.2 it uses ships with Windows. Requires Windows 10 1809+ or
Windows 11, 64-bit. If SmartScreen warns because the executable is not signed with a
paid certificate: **More info → Run anyway**.

It opens with a 0&ndash;100 health score, then every action is a measurement with a
button: cleanup, 51 reversible Windows tweaks, startup manager, winget installer and
updater, preinstalled-app removal, hardware/disk/battery info, Windows 11 readiness,
network and DNS diagnostics, Windows repair, restore points and an Undo Center. It never
disables Defender, Firewall, UAC, SmartScreen, Windows Update or the Store.

## Licença / License

Software proprietário. Todos os direitos reservados © rplinfo.
Proprietary software. All rights reserved © rplinfo.
