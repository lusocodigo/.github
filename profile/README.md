<p align="center">
  <img src="logotipo_lusocodigo.png" alt="Logótipo LusoCódigo" width="140" />
</p>

<h1 align="center">LusoCódigo (<code>.luso</code>)</h1>

<p align="center">
  <strong>Compilador multinível em Português Clássico e rigoroso — do silício ao alto nível, sem dependências externas em tempo de execução.</strong>
</p>

---

## Missão

O **LusoCódigo** nasce para tornar a programação de baixo, médio e alto nível acessível em **Português Clássico e rigoroso** para toda a comunidade lusófona. Em vez de esconder a máquina ou depender de palavras em inglês, separa claramente a linguagem da arquitetura através de tabelas externas em texto estruturado validadas por esquema.

## Arquitetura em 7 Níveis Pedagógicos

| Nível | Designação | Papel |
|---|---|---|
| **0.1** | Binário Direto e Visual | Dígitos binários literais (`0`/`1`) com visualização gráfica em texto (`█`/`░`) |
| **0.2** | Hexadecimal Direto | Representação octeto a octeto em hexadecimal |
| **0.3** | Montagem Clássica | Instruções nativas `1-para-1` do processador, ordem nativa e registos reais |
| **0.4** | Montagem Luso | Ordem uniforme `origem → destino` com preposições em Português |
| **1** | Montagem Portátil | Registos universais e síntese automática multi-arquitetura |
| **2** | Estruturado | Tipagem estática, funções, ciclos naturais, gestão de memória e blocos `montador_início` |
| **3** | Alto Nível | Estruturas, listas, dicionários, textos, contagem automática de referências e biblioteca padrão |

## Arquiteturas e Formatos Suportados

- **Processadores:** `x86_64`, `arm64`, `riscv64`, `avr`, `z80` e `mos6502`
- **Saídas nativas:** executáveis e objetos para Linux, Windows e macOS, binário puro e hexadecimal Intel
- **Ferramentas integradas:** simulador passo a passo, desmontador bidirecional, **Raio-X Pedagógico**, servidor de editor e extensão oficial para **Visual Studio Code** e **Antigravity IDE**

## Estado Atual

O compilador principal (`lusocodigo`) encontra-se na versão **`0.2.0`** (pré-lançamento experimental em preparação para abertura pública, compatível com **Python >= 3.12** e validado continuamente em Linux, Windows e macOS).
