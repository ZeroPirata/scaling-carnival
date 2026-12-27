# API de transações

Serviço gRPC em Go que recebe transações e calcula estatísticas de um período: quantidade, soma, média, menor e maior valor.

As transações ficam em memória, protegidas para acesso simultâneo, e se perdem quando o serviço para. As métricas no formato do Prometheus foram escritas sem usar a biblioteca oficial.

**Tecnologias:** Go 1.24, gRPC, Protocol Buffers, Nginx e Docker.

## Métodos

O contrato completo está em [`proto/task.proto`](proto/task.proto).

| Método | O que faz |
|---|---|
| `CriarTransacao` | Registra uma transação com `valor` e `dataHora` |
| `GetEstatistica` | Calcula as estatísticas dos últimos `time_travel` segundos. Com `0`, usa 60 |
| `LimparTransacoes` | Apaga todas as transações |
| `GetHealthCheck` | Envia o estado do serviço por stream, uma vez por segundo, cinco vezes |

`CriarTransacao` responde `InvalidArgument` quando:

- o valor é zero ou negativo;
- a data está vazia, no futuro ou fora do formato ISO 8601, como `2025-05-10T14:30:00Z`.

Sem transações no período, `GetEstatistica` devolve zero em todos os campos.

## Como executar

Com Go 1.24 ou mais novo:

```bash
go run ./cmd -debug
```

O gRPC responde na porta `4044` e as métricas em http://localhost:9091/metrics. A opção `-debug` mostra os logs no terminal; sem ela, eles vão para um arquivo.

As portas podem ser trocadas pelas variáveis `PORT` e `METRICS_PORT`, no ambiente ou em um arquivo `.env`.

### Com Docker

```bash
docker build -t transacoes .
docker run --rm -p 443:443 -p 9091:9091 transacoes
```

Nesse modo o Nginx recebe as chamadas gRPC com TLS na porta `443`. O certificado é autoassinado, criado durante o build, e serve só para uso local.

## Testes

```bash
go test ./...
```

Os testes cobrem o cálculo das estatísticas, o filtro por período e a janela de tempo.

## Organização

| Pasta | Conteúdo |
|---|---|
| `cmd` | Início do programa |
| `server` | Métodos gRPC, validações e servidor de métricas |
| `disk` | Armazenamento em memória |
| `utils` | Cálculos e filtros |
| `middleware` | Contagem e log de cada chamada |
| `modelos` | Transações, contadores e registro de métricas |
| `proto` | Contrato do serviço |
