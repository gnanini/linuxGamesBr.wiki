# Guia de Kernels Linux para Gaming

Uma compilação de kernels Linux especializados otimizados para diferentes casos de uso, com destaque em responsividade, baixa latência e performance em jogos.

---

## Kernels Otimizados para Desktop e Gaming

### Liquorix
**Link:** https://liquorix.net/

**Características:**
- Kernel entusiasta projetado para responsividade extrema em sistemas interativos
- Otimizado para baixa latência em produção de áudio/vídeo e redução de frame time deviations em jogos
- Construído a partir de configurações voltadas para Debian e fontes Zen
- Scheduler PDS/BMQ com timeslice reduzido (2ms ao invés de 4ms padrão)
- Desabilita DM-Crypt workqueues para melhor responsividade
- Mudanças no Virtual Memory subsystem para background-reclaim de hugepages
- Block layer com scheduler BFQ (melhor que mq-deadline padrão)
- CPUFreq tuning agressivo (ondemand down factor: 5, up threshold: 55)
- Instalação rápida: `curl -s 'https://liquorix.net/install-liquorix.sh' | sudo bash`
- Mantido por Damentz, que também contribui para o projeto Zen

**Ideal para:** Gamers que buscam máxima responsividade, streamers, produtores de áudio/vídeo

---

### XanMod
**Link:** https://xanmod.org/

**Características:**
- Kernel de propósito geral com foco em desktop responsivo e suave
- Procura tirar total vantagem de workstations de alta performance, gaming desktops, media centers
- Preemptive Full Tickless Kernel a 500Hz com CPU scheduler tuned
- RCU Boost para melhor responsividade e latência geral reduzida
- Block layer com BFQ I/O scheduler para responsividade superior
- TCP BBRv3 congestion control para melhor rede
- x86_64 advanced instruction set support (suporte a instruções avançadas)
- Patches parciais do Clear Linux incluídas
- Compilado com otimizações de instrução set avançadas
- Versão Real-Time (PREEMPT_RT) disponível para aplicações críticas
- Suporte completo para Debian, Ubuntu e Fedora

**Variantes principais:**
- **MAIN:** Versão padrão balanceada
- **EDGE:** Versão experimental com patches mais agressivos
- **LTS:** Long-term support baseada em kernel LTS
- **RT:** Real-time com PREEMPT_RT para latência garantida (áudio profissional, robótica, sistemas industriais)
- **BORE:** Versão com scheduler BORE para otimização adicional

**Ideal para:** Gamers hardcore, produtores de conteúdo, usuários que buscam performance agressiva

---

### CachyOS
**Link:** https://github.com/CachyOS/linux-cachyos

**Características:**
- Kernel otimizado para responsividade com múltiplas opções de scheduler (BORE, EEVDF, sched-ext)
- Kernel SCHED-EXT + BORE + Cachy Sauce com outros patches e melhorias
- Compilado com clang e ThinLTO para binários mais otimizados
- Profiling com AutoFDO (Automatic Feedback-Directed Optimization) para performance melhorada
- le9uo patch para significativa responsividade durante alto uso de memória
- Última BBRv3 do Google
- AMD P-State improvements
- NTSYNC patchset para melhor compatibilidade Wine/Proton
- Melhorias em criptografia e gerenciamento de memória
- Suporte para dispositivos MacOS T2 com patches t2linux
- Leitura de CPU energy per-core para usuários AMD
- 1000Hz tickrate para melhor responsividade

**Variantes principais:**
- **linux-cachyos:** Recomendado como padrão, usa scheduler BORE, 1000Hz
- **linux-cachyos-eevdf:** Tweaks para melhor responsividade do scheduler padrão
- **linux-cachyos-lts:** Baseado em kernel LTS com BORE, minimamente patcheado
- **linux-cachyos-hardened:** Versão hardened com patches de segurança
- **linux-cachyos-server:** Tuned para workloads de servidor (300Hz, sem preemption)
- **linux-cachyos-rt-bore:** Real-time preemption com scheduler BORE

**Ideal para:** Usuários Arch Linux/CachyOS que buscam máxima responsividade e otimizações de compilação

---

### Linux TKG
**Link:** https://github.com/Frogging-Family/linux-tkg

**Características:**
- Kernel customizável altamente modular para compilação local
- Sistema de build extremamente customizável com seleção de patches e tweaks
- Suporta múltiplos CPU schedulers (CFS, Project C PDS, Project C BMQ, MuQSS, CacULE)
- Patches de baixa latência especializados
- Customização extensiva via script de build
- Integração com patches de gaming (proton, wine, gameworks)
- Compilação otimizada por CPU específica
- Suporte para tuning de CPUFreq
- Patches de segurança e performance modulares
- Disponível em chaotic-aur
- Mantido por Etienne Juvigny

**Ideal para:** Power users que gostam de customização e compilar seu próprio kernel

---

### Project C (linux-prjc)
**Link:** https://gitlab.com/alfredchen/linux-prjc/

**Características:**
- Foco em CPU scheduling algorithms alternativos
- Fornece dois schedulers principais:
  - **BMQ (Bitmap Queue):** Scheduler otimizado para responsividade
  - **PDS (Priority and Deadline based Scheduler):** Baseado em prioridade e deadline
- Ambos os schedulers em um único patch
- Suporte para últimos dois kernels LTS
- Projeto ativo em desenvolvimento com participação em eventos de código aberto
- Busca melhorias fundamentais em scheduling sem focar em outras customizações

**Ideal para:** Usuários avançados interessados em testar scheduling algorithms alternativos

---

### pf-kernel
**Link:** https://pfkernel.natalenko.name/

**Características:**
- Kernel mantido por um engenheiro de kernel especializado
- Fornece patches awesome (incríveis) não mergeados na mainline
- Patches proeminentes incluem:
  - **UKSM:** Ultra-high performance memory deduplication
  - **DDCCI:** Monitor backlight control via software
  - **v4l2loopback:** Virtual video device support
  - **BBRv3:** Google's latest TCP congestion control
- Se o port para novos kernels não foi lançado oficialmente, o patchset fornece e suporta ports
- Disponível em repositório e AUR
- Mantém compatibilidade com múltiplas versões de kernel

**Ideal para:** Usuários avançados que buscam recursos não-mainline de qualidade comprovada

---

### Zen Kernel
**Link:** https://github.com/zen-kernel/zen-kernel

**Características:**
- Resultado de esforço colaborativo de hackers de kernel para o melhor kernel Linux possível para sistemas cotidianos
- Foco em responsividade e smoothness para desktop
- Incorpora patches de baixa latência e otimizações de scheduling
- Base para vários outros kernels populares (como Liquorix)
- Bem mantido com ativa comunidade de desenvolvedores
- Suporte oficial em distros como Arch Linux e Manjaro

**Variantes principais:**
- **Zen:** Versão padrão do kernel Zen
- **Zen-rt:** Variante com real-time preemption patches

**Ideal para:** Usuários que buscam responsividade desktop sem customização excessiva

---

### Nitrous
**Link:** Desenvolvido pela comunidade

**Características:**
- Kernel Linux modificado otimizado especificamente para Skylake e processadores mais novos
- Leverage recursos avançados de CPUs modernas
- Otimizações de instrução set específicas para arquitetura
- Performance aprimorada em workloads modernos

**Ideal para:** Usuários com CPUs Skylake e mais novas que buscam performance otimizada para arquitetura

---

### VFIO Kernel
**Link:** https://www.kernel.org/

**Características:**
- Kernel Linux com patches especializados para virtualização e PCI Passthrough
- Patches escritas por Alex Williamson (especialista em IOMMU e virtualização)
- Patches incluem:
  - **ACS Override:** Permite contornar restrições de separação de dispositivos
  - **i915 patches:** Otimizações para placas gráficas Intel integradas
- Habilita capacidade de fazer PCI Passthrough com KVM em máquinas compatíveis
- Essencial para gaming em VMs com acesso a GPU dedicada

**Ideal para:** Usuários de virtualização KVM que buscam PCI Passthrough (gaming em VMs)

---

## Kernels de Propósito Geral

### Linux Mainline
**Link:** https://www.kernel.org

**Características:**
- Kernel oficial mantido pela comunidade Linux
- Versões estáveis e bleeding-edge (mainline)
- Releases regulares com suporte de segurança
- Compatibilidade máxima com hardware e software
- Conservador em mudanças, foco em estabilidade e compatibilidade
- Base para todos os outros kernels especializados
- Sem otimizações agressivas de desktop/gaming por padrão

**Variantes principais:**
- **Stable:** Versão estável com alguns patches
- **Longterm (LTS):** Long-term support com múltiplas séries (LTS 6.6, LTS 5.15, etc.)
- **Next:** Bleeding edge com features pending
- **Git:** Construído do repositório Git de Linus Torvalds

**Ideal para:** Servidores, ambientes críticos, compatibilidade máxima, estabilidade

---

### Linux Hardened
**Link:** https://www.kernel.org

**Características:**
- Kernel focado em segurança com patches de hardening aplicados
- Mitiga exploits de kernel e userspace
- Ativa features de hardening upstream mais agressivas que a mainline
- Compilado com flags de segurança mais estritas
- Compatível com AppArmor e SELinux
- Suporte oficial em Arch Linux e outras distros

**Ideal para:** Sistemas que requerem máxima segurança, servidores, desktops em ambientes críticos

---

### Linux Realtime (Real-time Kernel)
**Link:** https://wiki.linuxfoundation.org/realtime/start

**Características:**
- Kernel com patches PREEMPT_RT que tornam quase todo o kernel preemptível
- Mantido por grupo pequeno de core developers liderados por Ingo Molnar
- Permite preemption com exceção de pequenas regiões de código ("raw_spinlock critical regions")
- Substitui spinlocks do kernel com mutexes com priority inheritance
- Move todas as interrupts e software interrupts para kernel threads
- Oferece latência previsível e garantida para aplicações críticas
- **Nota:** Real-time kernel support foi mergeado no Linux 6.12
- Disponível como linux-rt e linux-rt-lts

**Ideal para:** Produção de áudio profissional, sistemas com requisitos de tempo real, robótica, sistemas industriais

---

### Clear Linux
**Link:** https://github.com/clearlinux-pkgs/linux

**Características:**
- Kernel otimizado pela Intel com foco em performance geral
- Patches de performance do projeto Clear Linux da Intel (não mergeados na mainline)
- Otimizações CPU específicas para arquitetura Intel
- Tuning agressivo de subsistemas kernel
- Compilado com compiler flags otimizadas
- Melhorias em I/O, memory management e CPU scheduling
- Patches de performance que podem beneficiar todos os workloads
- Mantém compatibilidade com mainline

**Ideal para:** Usuários Intel que buscam performance geral otimizada

---

## Kernels Especializados

### Linux-Libre
**Link:** https://www.fsfla.org/ikiwiki/selibre/linux-libre/

**Características:**
- Kernel baseado em mainline com firmware proprietário removido
- 100% software livre (FSF approved)
- Remove blobs binários (firmware não-livre)
- Remove códigos proprietários
- Mantém compatibilidade com mainline
- Suporta múltiplas arquiteturas
- Ideal para usuários de distros 100% livres (Parabola, Hyperbola)
- Performance similar à mainline com melhor conformidade com filosofia free software

**Ideal para:** Usuários que priorizam software 100% livre, distros baseadas em free software

---

### Ubuntu Lowlatency (Real-Time Kernel)
**Link:** https://help.ubuntu.com/community/UbuntuStudio/RealTimeKernel

**Características:**
- Kernel Ubuntu com patches de real-time preemption
- Projetado para aplicações que requerem latência garantida
- Compatível com Ubuntu Studio e desktop systems
- PREEMPT_RT patches aplicadas
- Otimizado para trabalhos críticos de áudio/vídeo
- Suporte oficial do Ubuntu
- Reduz jitter e oferece comportamento mais previsível
- Pode ter impacto menor em throughput para ganho em latência
- Disponível através do gerenciador de pacotes Ubuntu

**Ideal para:** Produção de áudio profissional, vídeo em tempo real, aplicações sensíveis à latência

---

## Comparativa Resumida

| Kernel | Público-Alvo | Foco Principal | Instalação | Otimização |
|--------|-------------|----------------|-----------|-----------|
| **Liquorix** | Gamers/Streamers | Responsividade extrema | Muito fácil (script) | Agressiva |
| **XanMod** | Gamers avançados | Performance + gaming | Fácil (repo) | Agressiva |
| **CachyOS** | Usuários Arch | Responsividade compilada | Nativa no CachyOS | Muito agressiva |
| **Linux TKG** | Power users | Customização total | Compilação local | Muito agressiva |
| **Project C** | Entusiastas scheduler | Algoritmos alternativos | Compilação local | Moderada |
| **pf-kernel** | Usuários avançados | Recursos não-mainline | Compilação/AUR | Agressiva |
| **Zen Kernel** | Desktop geral | Responsividade desktop | Nativa em distros | Moderada |
| **Nitrous** | Skylake+ | Otimização arquitetura | Compilação local | Moderada |
| **VFIO** | Gaming em VMs | PCI Passthrough | Compilação local | Especializada |
| **Mainline** | Geral/Servidor | Compatibilidade | Nativa | Nenhuma |
| **Hardened** | Segurança crítica | Security hardening | Nativa em distros | Segurança |
| **Realtime** | Áudio/Robótica | Latência garantida | Compilação/Repo | Latência |
| **Clear Linux** | Usuários Intel | Performance geral | Moderada | Agressiva |
| **Linux-Libre** | Free software | Remoção de blobs | Nativa em distros livres | Nenhuma |
| **Ubuntu Lowlatency** | Profissionais áudio/vídeo | Real-time | Fácil (apt) | Moderada (latência) |

---

## Dicas de Escolha

**Para Gaming Competitivo:** Liquorix ou XanMod (MAIN/EDGE)
**Para Streaming + Gaming:** Liquorix ou XanMod RT
**Para Máxima Responsividade Desktop:** CachyOS ou Linux TKG
**Para Compatibilidade Máxima:** Mainline ou HWE
**Para Produção Profissional:** Ubuntu Lowlatency, Realtime Kernel ou XanMod RT
**Para Filosofia Free Software:** Linux-Libre
**Para Performance Intel:** Clear Linux
**Para PCI Passthrough / Gaming em VMs:** VFIO Kernel
**Para Recursos Não-Mainline:** pf-kernel
**Para Experimentation:** Project C, Linux TKG ou Zen Kernel

---

## Referências

Este guia foi baseado em pesquisa ativa dos projetos oficiais e complementado com informações da **[ArchWiki Kernel](https://wiki.archlinux.org/title/Kernel)**, referência consolidada sobre kernels Linux alternativos.

Para informações mais detalhadas sobre kernels em Arch Linux, incluindo métodos de compilação e troubleshooting, consulte o artigo completo na ArchWiki.

---

*Este guia é um post de referência para a wiki do Linux Games BR. Para mais informações sobre cada kernel, consulte os links de projeto oficiais.*