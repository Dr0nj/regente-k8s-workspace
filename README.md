# regente-workspace

Workspace de **definições de job** do Regente — a fonte de verdade que o
`regente-server` clona no boot (`-git-source`).

Usado pelo lab de Kubernetes ([regente-k8s](https://github.com/Dr0nj/regente-k8s)):
tirar as definições do disco e trazê-las do Git é o que permite rodar o server
com mais de uma réplica — cada pod clona este repo no próprio `emptyDir`, em vez
de disputar um volume `ReadWriteOnce`.

## Estrutura

```
definitions/<FOLDER>/.regente-folder.yaml   marcador de pasta
definitions/<FOLDER>/<job>.yaml             uma definição por arquivo
calendars/<nome>.yaml                       dias úteis / feriados
```

## Os jobs daqui

Apontam para o **DNS interno do cluster**
(`regente-server.regente.svc.cluster.local`), então o Regente monitora a própria
saúde de dentro do cluster. Rodam no SERVER-AGENT embutido, que executa
HTTP/REST sem precisar de agente externo instalado.
