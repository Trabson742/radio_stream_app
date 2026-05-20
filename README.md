# 🎵 RadioStream - Icecast Mobile Player

O **RadioStream** é um aplicativo mobile desenvolvido em **Flutter** focado no consumo de streaming de áudio de alta performance e baixa latência. O app se conecta a um servidor **Icecast** dedicado (executado via Docker em ambiente Linux) para transmitir fluxos de áudio contínuos em tempo real.

O projeto demonstra conceitos avançados de gerenciamento de estado, consumo de streams de rede e execução de serviços de áudio em segundo plano (background service) no ecossistema mobile.

## 📐 Arquitetura do Sistema

O fluxo da informação segue a estrutura abaixo:

```mermaid
graph LR
    A[Servidor Linux / Docker] -->|Stream de Áudio HTTP| B(Icecast Server)
    B -->|Muxing / Buffer| C[RadioStream App - Flutter]
    C -->|just_audio Background Service| D((Alto-falante Celular))
