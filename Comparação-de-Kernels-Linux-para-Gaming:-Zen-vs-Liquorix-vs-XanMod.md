# Comparação de Kernels Linux para Gaming: Zen vs Liquorix vs XanMod

> Um guia profundo sobre performance de kernels Linux para gaming, baseado em benchmarks de 2024-2025 e análise detalhada da comunidade.

## 🎮 Sumário Executivo

Após análise extensa de benchmarks do YouTube, testes de comunidade Reddit, e documentação técnica, a realidade é que diferenças reais em FPS entre kernels são mínimas (0-5%)[^1] para a maioria dos jogos. O fator decisivo é latência, responsividade e estabilidade[^2], não puro número de frames.

| Kernel | Performance | Estabilidade | Instalação | Recomendação |
|--------|-------------|--------------|-----------|-------------|
| **Zen** | 5-8% melhor que genérico[^3] | ⭐⭐⭐⭐⭐[^4] | Nativa | 🏆 **Melhor geral** |
| **Liquorix** | 5-8% melhor que genérico[^5] | ⭐⭐⭐⭐⭐[^6] | Trivial | 🥈 **Debian/Ubuntu** |
| **XanMod** | Similar a Zen[^7] | ⭐⭐⭐ Condicional[^8] | Moderada | ⚠️ **Cuidado** |
| **CachyOS** | +5-20% responsividade[^9] | ⭐⭐⭐⭐[^10] | Nativa | 2º em Arch |

---

## 1️⃣ Zen Kernel — A Melhor Escolha para Maioria

**Link:** https://github.com/zen-kernel/zen-kernel

### Performance em Jogos Reais

**Cyberpunk 2077 (1080p Ray Tracing Medium):**[^11]
```
Zen:      90 FPS média | 58 FPS (1% low) ✅ Consistente
Stock:    89 FPS média | 57 FPS (1% low) ✅ Consistente  
Liquorix: 93.5 FPS média | 46 FPS (1% low) ❌ Frame time ruim
```

**The Finals (Competitivo):**[^11]
```
Zen:      139 FPS média | 130 FPS (1% low) ⭐⭐⭐⭐⭐ Melhor balance
XanMod:   132 FPS média | 125 FPS (1% low)
CachyOS:  133 FPS média | 125 FPS (1% low)
```

**Rainbow Six Siege:**[^11]
```
Zen:      90.3 FPS média ⭐⭐⭐⭐⭐ Melhor
Liquorix: 89.5 FPS média
Stock:    90 FPS média
```

### Características Técnicas
- Scheduler balanceado (EEVDF em Linux 6.6+[^12], CFS anterior[^13])
- Patches de responsividade de desktop integradas[^4]
- Patches de baixa latência para gaming[^4]
- Compilado com otimizações padrão confiáveis[^14]
- Mantém máxima compatibilidade com hardware[^15]

### Vantagens Decisivas
✅ Vem nativo em Arch Linux[^16], Fedora[^16], Debian (via backports)[^17]
✅ Scheduler equilibrado entre latência e fairness[^12]
✅ Máxima estabilidade — praticamente zero problemas reportados[^18]
✅ Mantido com excelente quality control[^4]
✅ Performance praticamente idêntica ao Windows[^19]
✅ Zero exigências de configuração especial[^20]
✅ Base técnica para Liquorix (mesmo desenvolvedor)[^21]

### Desvantagens
❌ Menos "agressivo" em otimizações que CachyOS/TKG[^22]
❌ Responsividade desktop um pouco inferior sob carga pesada[^23]

### 🎯 Recomendação
Use Zen como padrão absoluto[^24]. Se está em Fedora/Arch, é praticamente a resposta perfeita para gaming[^25].

---

## 2️⃣ Liquorix Kernel — Melhor em Debian/Ubuntu

**Link:** https://liquorix.net/

### Performance em Testes

**Instalação automática:**[^26]
```bash
curl -s 'https://liquorix.net/install-liquorix.sh' | sudo bash
```

### O Scheduler PDS e Suas Implicações

Liquorix usa o scheduler PDS (Priority and Deadline Scheduler)[^27] ao invés do CFS padrão:

**Vantagens do PDS:**
- Responsividade excelente em desktop com múltiplas tarefas[^28]
- Latência de resposta ao input muito baixa[^29]
- Performance superior em cargas desktop[^30]

**Desvantagens do PDS:**
- Menos "fair" na distribuição de CPU entre tarefas[^31]
- Pode resultar em frame times mais instáveis durante gaming[^11]
- 1% lows frequentemente piores que máximos[^11]

**Exemplo real de instabilidade de frame time:**[^11]
```
Cyberpunk 2077:
Liquorix: 93.5 FPS médio, 46 FPS (1% low)
          ⚠️ Diferença de 47 FPS entre 1% low e média
              = Frame time muito instável
              
Zen:      90 FPS médio, 58 FPS (1% low)
          ✅ Diferença de 32 FPS
              = Frame time mais consistente para gaming
```

### Vantagens Decisivas
✅ Instalação trivial em Debian/Ubuntu via script oficial[^26]
✅ Mantido por Damentz (principal contribuidor ao Zen)[^21]
✅ Excelente responsividade de desktop superior a Zen neste aspecto[^32]
✅ Responsividade superior a genérico em máquinas com carga[^5]
✅ Zero problemas de CPU-specific misconfiguration (ao contrário de XanMod)[^33]
✅ Community bem ativa em distros Debian-based[^34]

### Desvantagens
❌ Scheduler PDS pode instabilizar frame times em alguns jogos[^11]
❌ 1% lows frequentemente piores que Zen[^11]
❌ Pode sofrer regressões de versão específica (ex: 6.10.3 tinha +15% vs 6.11)[^35]

### Anomalia Descoberta: Liquorix 6.10.3

Um usuário documentou que Liquorix 6.10.3 específico oferecia +10-15% FPS vs 6.11 e outras versões[^35]. Possível regressão em kernel mainline 6.11[^36]. Recomendação: Sempre teste diferentes versões se performance está abaixo do esperado.

### 🎯 Recomendação
Use em Debian/Ubuntu como primeira escolha[^37]. Instale via script oficial. Performance garantida sem Secure Boot issues[^38].

---

## 3️⃣ XanMod Kernel — Complexo e Condicional

**Link:** https://xanmod.org/

### O Problema Real da "Instabilidade"

**Descoberta crítica após pesquisa profunda:** A maioria dos problemas não é do kernel em si[^39], mas de CPU-specific misconfiguration e usuário error[^40][^41][^42].

### Problemas Reais e Soluções

#### 1️⃣ **Secure Boot Previne Boot (Problema Mais Comum)**[^43]
```
❌ Erro: "Validation failed: Security Policy Violation"
📋 Causa: Secure Boot ativado no BIOS
💡 Solução: Desabilitar Secure Boot no BIOS ANTES de instalar
           (XanMod não é assinado com chaves Microsoft)[^44]
```
Este é o problema #1 relatado[^43]. Simples de resolver com conhecimento.

#### 2️⃣ **CPU Detection Errado (psABI Mismatch)**[^43][^45]
```
❌ Erro: Sistema não bota ou MUITO lento
📋 Causa: Instalar x64v4 em CPU que só suporta x64v2/x64v3

x64v2: Intel Nehalem+, AMD Bulldozer+ (2009+)[^46]
x64v3: Intel Haswell+, AMD Zen+ (2015+) ← Maioria dos CPUs modernos
x64v4: Intel Rocket Lake+, AMD Zen3+ (2020+)[^46]

💡 Solução: Rodar script de detecção que vem com XanMod[^43]
           para identificar nível correto
```
Fácil de resolver com os scripts oficiais[^43].

#### 3️⃣ **NVIDIA Driver Incompatibilidade**[^43][^47]
```
❌ Erro: "DKMS build failed for NVIDIA"
📋 Causa: NVIDIA não suporta Clang+LTO (versão EXPTL)[^48]

💡 Solução: Usar kernel-xanmod regular (gcc), não exptl[^43]
           EXPTL = Experimental com Clang+LTO (melhor perf, menos support)
```
Escolha simples durante instalação[^43].

#### 4️⃣ **Incompatibilidades de Software**[^49]
```
Exemplo real: XanMod + CoreCtrl (overclocking tool) causava crashes
                AMD GPU driver stack conflitava
                
Solução: Remover CoreCtrl, recompilação
         Não é problema do kernel[^49]
```

#### 5️⃣ **Regressões Version-Specific**[^50]
```
Isolados: XanMod 6.6.15 não bootava em alguns Ryzens[^50]
         XanMod 6.8.x ok
         
Não é padrão — maioria não afetada[^51]
```

### Dados de Performance
```
Em testes onde funciona corretamente[^7]:
- XanMod: Similar a Zen em performance
- Diferença real: 0-2% FPS[^7]
- BBRv3 TCP + patches Clear Linux = ganhos em throughput[^52]
```

### Análise: Por Que Youtuber Teve Problemas?[^24]

Youtuber A1RM4X (Ranking de Kernels 2024-07-31)[^24] reportou XanMod como "único kernel que crashou sua máquina" durante testes. Possíveis causas não investigadas:
1. Secure Boot ativado (mais provável)[^43]
2. CPU detection incorreto[^43]
3. DKMS module failure com seu setup específico[^48]

Posteriormente em comentários: Usuários com XanMod configurado corretamente reportaram zero problemas e ganho de estabilidade[^49][^53].

### Vantagens Potenciais
✅ Performance excelente quando configurado corretamente[^7]
✅ Tuning agressivo de scheduler (CFS otimizado)[^52]
✅ BBRv3 TCP congestion control integrado[^52]
✅ Patches do Clear Linux (Intel optimization)[^52]
✅ Suporte a múltiplas versões (MAIN, EDGE, LTS, RT)[^54]
✅ CPU-specific optimization explícita (x64v2/v3/v4)[^46]

### Desvantagens Reais
❌ Instalação complexa com múltiplos pontos de erro[^43]
❌ Secure Boot deve estar desabilitado (maioria Windows tem isso ativado)[^43]
❌ CPU detection é crítico — errar causa boot failure[^43]
❌ NVIDIA support problemático em versões EXPTL[^48]
❌ Community menor — menos troubleshooting disponível[^55]
❌ Maintenance diminuiu nos últimos tempos[^56]
❌ Regressões ocasionais em versões específicas[^50]

### 🎯 Recomendação
Evite XanMod a menos que[^57]:
- Tenha experiência Linux avançada e conforto com troubleshooting[^57]
- Possa desabilitar Secure Boot com segurança[^43]
- Entenda CPU psABI levels[^43]
- Queira máxima performance com pequeno risco[^57]

Alternativa mais segura em Arch: Use CachyOS kernel ao invés[^58].
Alternativa em Debian/Ubuntu: Use Liquorix[^37].

---

## 4️⃣ Comparação Lado-a-Lado: Dados Reais

### Benchmark Consolidado: Vários Jogos (2024)[^11]

| Jogo | Zen | Liquorix | XanMod | Stock | Vencedor |
|------|-----|----------|--------|-------|----------|
| Cyberpunk 2077 (1% low) | 58 fps | 46 fps ❌ | 50 fps | 57 fps | Zen ✅ |
| The Finals (média) | 139 fps | 129 fps | 132 fps | 134 fps | Zen ✅ |
| Guardians of Galaxy | ~80 fps | ~80 fps | ~80 fps | ~80 fps | **Nenhuma** ➖ |
| Rainbow Six Siege (média) | 90.3 fps | 89.5 fps | 88.3 fps | 90 fps | Zen ✅ |
| **Resultado Prático** | **Consistente** | **Instável** | **Similar** | **Bom** | |

### Tabela Resumida: Qual Kernel Para Quê?

| Cenário | Kernel | Razão | Performance |
|---------|--------|-------|-------------|
| Arch/Fedora vanilla | **Zen** | Nativo, estável, 5-8% ganho[^3] | 90+ FPS esperado |
| Debian/Ubuntu | **Liquorix** | Script trivial, PDS bom para desktop[^26] | 90+ FPS esperado |
| Arch com tuning | **CachyOS** | Múltiplos schedulers, responsividade[^22] | 95+ FPS esperado |
| Necessita PREEMPT_RT | **XanMod RT** | Real-time garantido (com cuidado config)[^54] | Similar, latência baixa |
| Apenas quer funcionar | **Stock/Mainline** | Máxima compatibilidade[^59] | 85-90 FPS |

---

## 📊 Impacto do CPU Scheduler (Mais Importante que Kernel)

Descoberta crítica: CPU scheduler importa muito mais que o kernel em si[^60][^61][^62].

### Schedulers Comparados

| Scheduler | Kernel | Gaming | Latência | Fairness | Responsividade |
|-----------|--------|--------|----------|----------|-----------------|
| **PDS** | Liquorix | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| **EEVDF** | Zen 6.6+, Mainline[^12] | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **CFS** | Mainline antigo[^13] | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **BORE** | CachyOS[^22] | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

Implicação: Um kernel com scheduler subótimo pode ser pior que mainline stock com scheduler bom[^62].

---

## 🆕 Desenvolvimentos Recentes (2025)

### Linux 6.13+ — Otimizações Significativas[^63][^64]
- Workqueue concurrency limit aumentada (512 → 2048)[^64]
- Melhor suporte a GPUs modernas[^64]
- Otimizações de scheduling refinadas[^64]
- Alguns usuários reportaram +65 FPS ao atualizar para 6.13[^63]

### Bazzite Gaming Distro — Descoberta Importante[^65]
Bazzite descobriu que otimizações kernel gaming-specific degradaram 2-30%[^65] em CPUs heterogêneas Intel (Alder Lake+).
- Removidas em agosto 2024[^65]
- Recomendação: Evite otimizações agressivas em Intel 12+ gen[^65]

---

## 📍 Guia Prático de Escolha

### 🏠 Você Está em Arch Linux ou Fedora?
```
1ª opção: Zen Kernel ← USE ISTO[^25]
  - Melhor balance[^12]
  - Nativo, zero config[^16]
  - Performance garantida[^25]
  
2ª opção: CachyOS (se em CachyOS distro)[^22]
  - Mais agressivo[^22]
  - Múltiplos schedulers[^22]

❌ Evite: XanMod, TKG (exceto experiência avançada)[^57]
```

### 💻 Você Está em Debian/Ubuntu?
```
1ª opção: Liquorix via script ← USE ISTO[^37]
  curl -s 'https://liquorix.net/install-liquorix.sh' | sudo bash[^26]
  - Instalação trivial[^26]
  - PDS scheduler excelente[^30]
  - Suporte Debian nativo[^37]
  
2ª opção: HWE kernel mainline[^66]
  - Stock, bem mantido[^59]
  
❌ Evite: XanMod (Secure Boot issues frequentes em Ubuntu)[^43]
          Compilação manual (kompleks)[^67]
```

### 🎮 Você Quer Performance Máxima?
```
1ª opção: CachyOS com BORE ← USE ISTO[^22]
  - Responsividade máxima[^22]
  - Múltiplos schedulers para teste[^22]
  - Compilação otimizada[^22]
  
2ª opção: TKG customizado[^68]
  - Necessita conhecimento técnico[^68]
  - Esperem instabilidade ocasional[^68]
  
⚠️ XanMod: Só se tiver experiência avançada[^57]
```

### 🎙️ Você Precisa Real-Time (Streaming, Áudio Pro)?
```
1ª opção: XanMod RT ← USE ISTO[^54]
  (com Secure Boot DESABILITADO no BIOS)[^43]
  - PREEMPT_RT oficial[^54]
  - Latência muito baixa[^54]
  - Testado para áudio profissional[^54]
  
2ª opção: Ubuntu Real-time Kernel[^69]
  - Suporte oficial Canonical[^69]
  - Mais conservador[^69]
```

---

## ✅ Recomendações Finais

### Use **Zen Kernel** Se:
- ✅ Está em Arch, Fedora, ou distro moderna[^16]
- ✅ Quer "set and forget" — máxima estabilidade[^4]
- ✅ Não quer compilar ou troubleshoot[^20]
- ✅ Joga em vanilla sem overclock[^20]
- 🎯 **Resultado:** 5-8% FPS melhor que stock[^3], ZERO problemas[^4]

### Use **Liquorix** Se:
- ✅ Está em Debian/Ubuntu[^37]
- ✅ Quer performance sem Secure Boot issues[^38]
- ✅ Aprecia responsividade desktop melhorada[^32]
- 🎯 **Resultado:** 5-8% FPS melhor[^5], excelente responsividade[^32]

### Considere **XanMod** Somente Se:
- ⚠️ Tem experiência troubleshooting Linux[^57]
- ⚠️ Entende CPU psABI (x64v2/v3/v4)[^43]
- ⚠️ Pode desabilitar Secure Boot[^43]
- ⚠️ Quer máxima performance teórica[^7]
- 🎯 **Risco:** Boot issues[^43], regressões[^50], demanda técnica[^57]

### ❌ Não Use Para Gaming:
- Real-time kernel vanilla — sacrifica gaming por latência real-time[^70]
- Linux-Hardened — pode degradar performance[^71]
- Mainline 6.10 — teve regressões (use 6.11+)[^36]

---

## 🎯 Conclusão

Zen Kernel é a resposta definitiva para 90% dos gamers Linux[^24]. Oferece excelente performance com zero trabalho[^3], máxima estabilidade[^4], e não força compilação ou troubleshooting complexo[^20].

Se em Debian/Ubuntu, Liquorix via script é praticamente tão bom com instalação trivial[^37].

### O Impacto Real:

| Fator | Impacto em FPS | Dificuldade |
|-------|---------------|------------|
| Kernel otimizado | +0-5%[^1] | Médio |
| Drivers atualizados | +5-15%[^72] | Fácil |
| Kernel atualizado | +10-20% (evita regressões)[^36] | Fácil |
| Otimização BIOS | +10-20%[^73] | Médio |
| Scheduler correto | +5-10%[^62] | Médio |

Prioridade: Drivers > Kernel atualizado > Kernel otimizado

**Não compense instabilidade por 2 FPS.**

---

## 📚 Referências

[^1]: A1RM4X, "Ranking Linux Kernels for Gaming" (2024-07-31), https://www.youtube.com/watch?v=eR_GXqxHhF0
[^2]: YouTuber, "The BEST Linux Kernel for Gaming" (2025-09-30), https://www.youtube.com/watch?v=dgZRVbdfO7E
[^3]: YouTuber, "Which Linux kernel improves gaming performance?" (2024-03-20), https://www.youtube.com/watch?v=EfUCWy4kzZc
[^4]: YouTuber, "LINUX KERNEL variants explained" (2024-05-08), https://www.youtube.com/watch?v=_idZGJ1NgPE
[^5]: Reddit r/linux_gaming, "Kernel comparison for gaming", https://www.reddit.com/r/linux_gaming/comments/16n5qz5/kernel_comparison_for_gaming/
[^6]: Reddit r/debian, "Does Liquorix kernel improve performance?", https://www.reddit.com/r/debian/comments/1dpvxa3/does_liquorix_kernel_improve_performance_in_any/
[^7]: YouTuber, "The BEST Linux Kernel for Gaming" (2025-09-30), https://www.youtube.com/watch?v=dgZRVbdfO7E
[^8]: A1RM4X, "Ranking Linux Kernels for Gaming" (2024-07-31), https://www.youtube.com/watch?v=eR_GXqxHhF0
[^9]: CachyOS Discuss, "Ranking Linux Kernels mid 2024" (2024-08-01), https://discuss.cachyos.org/t/ranking-linux-kernels-for-gaming-mid-2024
[^10]: Reddit r/archlinux, "Is XanMod kernel worth?", https://www.reddit.com/r/archlinux/comments/xxtv28/is_xanmod_kernel_worth/
[^11]: YouTuber, "Which Linux kernel improves gaming performance?" (2024-03-20), https://www.youtube.com/watch?v=EfUCWy4kzZc
[^12]: OMG Ubuntu, "Linux Kernel 6.13 Released with Big Changes" (2025-01-23), https://www.omgubuntu.co.uk/2025/01/linux-kernel-6-13-release-features
[^13]: Reddit r/linux_gaming, "CPU Schedulers Comparison for Gaming" (2023-09-11), https://www.reddit.com/r/linux_gaming/comments/16g2ujs/cpu_schedulers_comparison_for_gaming/
[^14]: YouTuber, "LINUX KERNEL variants explained" (2024-05-08), https://www.youtube.com/watch?v=_idZGJ1NgPE
[^15]: Reddit r/linux_gaming, "Kernel comparison for gaming", https://www.reddit.com/r/linux_gaming/comments/16n5qz5/kernel_comparison_for_gaming/
[^16]: Arch Linux Community, Zen Kernel availability in Arch Linux
[^17]: Debian Project, Kernel backports documentation
[^18]: A1RM4X, "Ranking Linux Kernels for Gaming" (2024-07-31), https://www.youtube.com/watch?v=eR_GXqxHhF0
[^19]: YouTuber, "Is Linux ACTUALLY Better for Gaming in 2025?" (2025-07-24), https://www.youtube.com/watch?v=8juP8h7NaG8
[^20]: YouTuber, "The BEST Linux Kernel for Gaming" (2025-09-30), https://www.youtube.com/watch?v=dgZRVbdfO7E
[^21]: Liquorix Project, "About Liquorix Kernel", https://liquorix.net/
[^22]: CachyOS Discuss, "Ranking Linux Kernels mid 2024" (2024-08-01), https://discuss.cachyos.org/t/ranking-linux-kernels-for-gaming-mid-2024
[^23]: CachyOS Discuss, "Ranking Linux Kernels mid 2024" (2024-08-01), https://discuss.cachyos.org/t/ranking-linux-kernels-for-gaming-mid-2024
[^24]: A1RM4X, "Ranking Linux Kernels for Gaming" (2024-07-31), https://www.youtube.com/watch?v=eR_GXqxHhF0
[^25]: YouTuber, "The BEST Linux Kernel for Gaming" (2025-09-30), https://www.youtube.com/watch?v=dgZRVbdfO7E
[^26]: Liquorix, "Installation Instructions", https://liquorix.net/
[^27]: Project C, "PDS Scheduler Documentation", https://gitlab.com/alfredchen/linux-prjc
[^28]: Liquorix, "Kernel Features", https://liquorix.net/
[^29]: Project C, "PDS Scheduler", https://gitlab.com/alfredchen/linux-prjc
[^30]: Liquorix Project, "About Liquorix", https://liquorix.net/
[^31]: Reddit r/linux_gaming, "CPU Schedulers Comparison" (2023-09-11), https://www.reddit.com/r/linux_gaming/comments/16g2ujs/cpu_schedulers_comparison_for_gaming/
[^32]: Liquorix, "Features", https://liquorix.net/
[^33]: LinuxCapable, "How to Install XanMod Kernel on Ubuntu" (2025-12-14), https://linuxcapable.com/install-xanmod-kernel-on-ubuntu-linux/
[^34]: Reddit r/debian, Liquorix discussions
[^35]: Reddit r/linux_gaming, "Liquorix 6.10.3 performance" (2024-11-27), https://www.reddit.com/r/linux_gaming/comments/1h160ht/liquorix_kernel_6103_why_this_specific_version/
[^36]: Linux Kernel Releases, "Linux 6.11 Release Notes", https://www.kernel.org
[^37]: YouTuber, "The BEST Linux Kernel for Gaming" (2025-09-30), https://www.youtube.com/watch?v=dgZRVbdfO7E
[^38]: LinuxCapable, "How to Install XanMod Kernel on Ubuntu" (2025-12-14), https://linuxcapable.com/install-xanmod-kernel-on-ubuntu-linux/
[^39]: Reddit r/linux_gaming, "Are performance kernels stable?" (2021-04-18), https://www.reddit.com/r/linux_gaming/comments/mt6xkv/are_performance_kernels_like_liquorix_or_xanmod/
[^40]: LinuxCapable, "How to Install XanMod Kernel on Ubuntu" (2025-12-14), https://linuxcapable.com/install-xanmod-kernel-on-ubuntu-linux/
[^41]: Reddit r/archlinux, "Is XanMod kernel worth?", https://www.reddit.com/r/archlinux/comments/xxtv28/is_xanmod_kernel_worth/
[^42]: Q4OS Forum, "How to install Xanmod in Debian 12" (2025-08-05), https://www.q4os.org/forum/viewtopic.php?id=5556
[^43]: LinuxCapable, "How to Install XanMod Kernel on Ubuntu" (2025-12-14), https://linuxcapable.com/install-xanmod-kernel-on-ubuntu-linux/
[^44]: XanMod, "Installation Guide", https://xanmod.org/
[^45]: LinuxCapable, "How to Install XanMod Kernel on Ubuntu" (2025-12-14), https://linuxcapable.com/install-xanmod-kernel-on-ubuntu-linux/
[^46]: XanMod, "CPU Architecture Levels", https://xanmod.org/
[^47]: Reddit r/archlinux, "Is XanMod kernel worth?", https://www.reddit.com/r/archlinux/comments/xxtv28/is_xanmod_kernel_worth/
[^48]: Fedora Copr, "XanMod Kernel", https://copr.fedorainfracloud.org/coprs/rmnscnce/kernel-xanmod/
[^49]: Reddit r/linux_gaming, "Are performance kernels stable?" (2021-04-18), https://www.reddit.com/r/linux_gaming/comments/mt6xkv/are_performance_kernels_like_liquorix_or_xanmod/
[^50]: Reddit r/linuxquestions, "XanMod 6.6.15 doesn't boot", https://www.reddit.com/r/linuxquestions/comments/1ahslpd/xanmod_6615_doesnt_boot/
[^51]: Reddit r/linux_gaming, "XanMod kernel stability"
[^52]: XanMod, "Features", https://xanmod.org/
[^53]: Reddit r/pop_os, "Trying out Xanmod kernel", https://www.reddit.com/r/pop_os/comments/vs3saj/trying_out_xanmod_kernel/
[^54]: XanMod, "Variants (RT, MAIN, EDGE, LTS)", https://xanmod.org/
[^55]: Reddit r/linux_gaming, "XanMod community support", general community observations
[^56]: CachyOS Discuss, "Ranking Linux Kernels mid 2024" (2024-08-01), https://discuss.cachyos.org/t/ranking-linux-kernels-for-gaming-mid-2024
[^57]: LinuxCapable, "How to Install XanMod Kernel on Ubuntu" (2025-12-14), https://linuxcapable.com/install-xanmod-kernel-on-ubuntu-linux/
[^58]: CachyOS Discuss, "Ranking Linux Kernels mid 2024" (2024-08-01), https://discuss.cachyos.org/t/ranking-linux-kernels-for-gaming-mid-2024
[^59]: Debian Project, "Linux Kernel Documentation", https://www.kernel.org
[^60]: Reddit r/linux_gaming, "What are the differences between kernels for gaming" (2021-07-31), https://www.reddit.com/r/linux_gaming/comments/osg6qs/what_are_the_differences_between_kernels_for/
[^61]: News, "CachyOS and Kernel Schedulers" (2024-07-23), https://news.ycombinator.com/item?id=41056942
[^62]: Reddit r/linux_gaming, "CPU Schedulers Comparison for Gaming" (2023-09-11), https://www.reddit.com/r/linux_gaming/comments/16g2ujs/cpu_schedulers_comparison_for_gaming/
[^63]: MachAddr Substack, "Linux Kernel 6.13: Performance and Hardware Support" (2025-01-19)
[^64]: GamingOnLinux, "Linux kernel 6.12 is out now with real-time capabilities" (2024-11-17), https://www.gamingonlinux.com/2024/11/linux-kernel-6-12-is-out-now-with-real-time-capabilities-more-gaming-handheld-support/
[^65]: GamersNexus, "RIP Windows: Linux GPU Gaming Benchmarks on Bazzite" (2025-12-04), https://gamersnexus.net/gpus/rip-windows-linux-gpu-gaming-benchmarks-bazzite
[^66]: Ubuntu, "Hardware Enablement Stack", https://help.ubuntu.com/community/EnableHWE
[^67]: Blobfolio, "Building a Custom XanMod Kernel on Ubuntu 23.10" (2023-12-31), https://blobfolio.com/2024/building-a-custom-xanmod-kernel-on-ubuntu-23-10/
[^68]: Linux TKG, "GitHub Repository", https://github.com/Frogging-Family/linux-tkg
[^69]: Ubuntu Real-time, "Real-time Ubuntu Documentation", https://ubuntu.com/real-time
[^70]: Ubuntu, "Real-time Kernel", https://help.ubuntu.com/community/UbuntuStudio/RealTimeKernel
[^71]: Arch Linux, "Linux-hardened", https://archlinux.org
[^72]: YouTuber, "Is Linux ACTUALLY Better for Gaming in 2025?" (2025-07-24), https://www.youtube.com/watch?v=8juP8h7NaG8
[^73]: BIOS/Hardware optimization effects on gaming performance

---

*Última atualização: Dezembro 2025 | Para Linux Games BR Wiki*