# ADR-0014: MinIO e mc numa imagem própria, construída do código-fonte

## Estado

Proposta em 2026-12-09, a aceitar pelo Rafa. Escolha do Claude durante a sessão autônoma: a alternativa preserva as decisões vigentes (MinIO no `lab-infra`, D-40) e só troca a origem da imagem.

## Contexto

O `lab-infra` usava `quay.io/minio/minio` e `quay.io/minio/mc`, com tags lembradas e sem digest, porque o registry pediu autenticação em 2026-12-06. Em 2026-12-09 a situação foi conferida:

- `quay.io/minio/minio` e `quay.io/minio/mc` respondem `UNAUTHORIZED` ao pull anônimo, enquanto `quay.io/argoproj/*`, no mesmo registry, abre sem login. Ou seja, a negação é dos repositórios da MinIO.
- `minio/minio` não existe mais no Docker Hub (`object not found` na API, enquanto `library/python` responde 200).
- `dl.min.io` responde HTTP 410 aos binários.
- O código-fonte segue público. As tags `RELEASE.2025-10-15T17-29-55Z` (minio, a última) e `RELEASE.2025-08-13T08-35-41Z` (mc) existem no GitHub da MinIO.

Sem imagem, o `make up` para no `ImagePullBackOff` do MinIO, e com ele o `intake-adapter` e a triagem, que dependem do bucket.

## Decisão

1. **Uma imagem própria com os dois binários**, `ghcr.io/open-eda-labs/minio`, construída por `lab-infra/images/minio/Dockerfile`. Os binários saem de `go install` pinado pelo commit da tag, com a tag e o commit gravados na versão. A base de build é o mesmo `golang` do `agent-workflows`, e a final é `debian:12.12-slim`, as duas por digest. A final tem shell porque o Job `minio-users` roda `sh users.sh`. O servidor e o Job usam a mesma imagem: um pin só.
2. **MinIO sobe para `RELEASE.2025-10-15T17-29-55Z`**, a última tag publicada. A anterior (`2025-09-07`) só estava ali por ser a lembrada.
3. **Publicação por tag git, como no `agent-step-images`.** A tag `minio-<tag da MinIO>`, feita por humano, roda o `.github/workflows/release.yml` do `lab-infra`. O digest impresso no resumo vai para o `k8s/kustomization.yaml`.

## Alternativas descartadas

- **Outro armazenamento S3** (SeaweedFS, Garage): mudaria uma peça testada (usuários de menor privilégio, cliente Go do adapter, cliente Python da triagem) por causa de distribuição, não de função.
- **Imagem de terceiros** (forks ou distribuições que reempacotam a MinIO): outra cadeia de confiança e, em geral, só a tag `latest` gratuita, o que contraria D-40.

## Consequências

- Uma imagem a mais para publicar antes do `make up` (item na lista do Rafa).
- Atualizar o MinIO é trocar `MINIO_TAG` e `MINIO_COMMIT` no Dockerfile e criar uma tag nova. Correção de segurança depende de a MinIO continuar publicando tags no código-fonte.
- Testado na sessão: imagem construída; servidor rodando só leitura como UID 1000; Job `minio-users` com o `mc` da imagem criando bucket, policies e usuários; todos os casos de permissão do teste de usuários. Não testado: em cluster e em arm64.
