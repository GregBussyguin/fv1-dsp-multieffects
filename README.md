# Processador multiefeitos de áudio com Spin FV-1

Plataforma de processamento digital de sinais de áudio para instrumentos musicais baseada no circuito integrado dedicado Spin Semiconductor FV-1.

O projeto inclui estágio analógico de entrada e saída (buffer de alta impedância, filtragem anti-aliasing e reconstrução), placa de circuito impresso projetada no Eagle CAD, controle de parâmetros por microcontrolador e banco de efeitos programados em Assembly do FV-1 (`.spn`).

O relatório técnico completo da montagem está disponível em [`docs/Relatorio_Final_Oficina_Integracao.pdf`](docs/Relatorio_Final_Oficina_Integracao.pdf).

---

## Efeitos desenvolvidos (`dsp-programs/`)

O repositório contém 14 algoritmos de áudio implementados em arquivos `.spn`:

* Reverbs: Hall, Room, Spring, Shimmer, Reverse Reverb, Lo-Fi, Pitch Reverb e Reverb Echo.
* Modulações: Phaser, Vibrato e Tremolo.
* Delays: Pitch Delay, Tape Reverse Delay e Random Delay.
* Pitch Shifting: Polyphonic Octaver.

---

## Estrutura do repositório

```text
fv1-dsp-multieffects/
├── docs/                        # Relatório técnico e fotos da montagem
│   ├── Relatorio_Final_Oficina_Integracao.pdf
│   └── bancada_foto.jpeg
├── dsp-programs/                # Códigos dos efeitos em Assembly (.spn)
│   ├── Reverb_Shimmer.spn
│   ├── Polyphonic_Octaver.spn
│   └── ...
├── hardware/                    # Projeto eletrônico no Eagle CAD
│   ├── FV-1 esquemático.sch     # Diagrama esquemático
│   ├── FV-1 esquemático.brd     # Layout da placa
│   └── FV-1 esquemático.pdf     # Esquemático exportado em PDF
└── firmware/                    # Firmware de controle e seleção de bancos
    ├── esp32/
    └── arduino/
```

---

## Especificações de hardware

* Processador DSP: Spin Semiconductor FV-1 (acumulador de 28 bits, amostragem de áudio a 32.768 kHz)
* Memória de programas: EEPROM I2C (24LC32) para bancos de efeitos externos
* Condicionamento de áudio: amplificadores operacionais para buffer de entrada, filtro passa-baixa ativo Sallen-Key anti-aliasing na entrada e filtro de reconstrução na saída
* Alimentação: 9V DC com reguladores lineares dedicados para a seção analógica e digital
