# Clínica Veterinária

Sistema simples de atendimento veterinário em Java.

## Estrutura

```
clinica/
├── Tutor.java
├── Animal.java
├── ServicoVeterinario.java
├── Atendimento.java
├── Main.java
├── state/
│   ├── Situacao.java        (interface - State)
│   ├── Agendado.java
│   ├── EmAtendimento.java
│   ├── Finalizado.java
│   └── Cancelado.java
├── observer/
│   ├── Observador.java      (interface - Observer)
│   ├── AvisoTutor.java
│   ├── AvisoVeterinario.java
│   └── AvisoRecepcao.java
└── decorator/
    ├── Taxa.java            (interface - Decorator)
    ├── DescontoAdotado.java
    ├── TaxaDomiciliar.java
    └── BanhoPosConsulta.java
```

## Padrões de projeto

| Padrão | Onde | Para quê |
|--------|------|----------|
| State | `state/` | Controla transições de situação sem if/switch |
| Observer | `observer/` | Avisa interessados automaticamente ao mudar situação |
| Decorator | `decorator/` | Combina regras de preço livremente |

## Transições permitidas

```
Agendado → EmAtendimento → Finalizado
Agendado → Cancelado
```

## Como executar

```bash
javac -d out $(find src -name "*.java")
java -cp out clinica.Main
```

## Casos de teste

- **Caso 1** — transição válida: Agendado → EmAtendimento → Finalizado
- **Caso 2** — transição inválida: Finalizado → Cancelado lança exceção
- **Caso 3** — avisos automáticos via Observer
- **Caso 4** — valor final com taxa domiciliar + banho + desconto adotado = R$ 297,00
