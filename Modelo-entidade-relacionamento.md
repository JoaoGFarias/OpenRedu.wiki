# Modelo entidade relacionamento

O objetivo desta página é dar uma visão geral, e também mais particular de alguns conceitos importantes, dos relacionamentos entre os modelos da aplicação.

Os diagramas apresentados nesta página foram gerados com a gem [`rails-erd`](http://voormedia.github.io/rails-erd/). A notação de Charles Bachman (1992) foi usada para indicar se um relacionamento é opcional (ponto aberto) ou obrigatório (ponto fechado). Mais detalhes sobre o significado de cada tipo de relacionamento pode ser encontrado na [documentação do projeto Rails ERD](http://voormedia.github.io/rails-erd/gallery.html#notations).

Os diagramas estão simplificados (sem atributos), mas é possível ter acesso a um PDF com a versão completa (com atributos) clicando na imagem. Nos conceitos mais específicos alguns relacionamentos também foram removidos para simplificar os pontos principais.

## Índice

- [Geral](#geral)
- [Hierarquia AVA](#hierarquia-ava)
	- [Ambiente](#ambiente)
	- [Curso](#curso)
	- [Disciplina](#disciplina)
	- [Módulo](#modulo)
	- [Aula ](#aula)
- [Usuário](#usuario)
- [Chat](#chat)
- [Planos](#planos)
- [Mural](#mural)

## Geral

Neste diagrama temos uma visão geral de todos os modelos encontrados no projeto do Openredu:

[![Geral](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Geral.jpg)](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Geral.pdf)

## Hierarquia AVA

Um dos conceitos principais do projeto é a hierarquia do Ambiente Virtual de Aprendizagem (AVA). Ela pode ser resumida em:

```
Ambiente (Environment)
├── Curso (Course)
│   ├── Disciplina (Space)
│   │   ├── Módulo (Subject)
│   │   │   ├── Aula (Lecture)
```

[![AVA](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/AVA.jpg)](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/AVA.pdf)

### Ambiente

[![Ambiente](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Ambiente.jpg)](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Ambiente.pdf)

### Curso

[![Curso](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Curso.jpg)](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Curso.pdf)

### Disciplina

[![Disciplina](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Disciplina.jpg)](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Disciplina.pdf)

### Módulo

[![Módulo](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/M%C3%B3dulo.jpg)](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/M%C3%B3dulo.pdf)

### Aula

[![Aula](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Aula.jpg)](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Aula.pdf)

#### Exercício

[![Exercício](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Exerc%C3%ADcio.jpg)](https://dl.dropboxusercontent.com/u/6048973/openredu/diagramas/Exerc%C3%ADcio.pdf)

## Usuário

## Chat

## Planos

## Mural


