```mermaid
graph TD
  ENTRADA_TRIFASICA(Entrada Trifasica)-->QUADRO_CONTROLE(Controle Gerador)
  GERADOR(Gerador)-->QUADRO_CONTROLE
  QUADRO_CONTROLE-->QUADRO_INFERIOR(Quadro disjuntores)

  QUADRO_INFERIOR-->NB1(No-Break 1 - 15KVA)
  QUADRO_INFERIOR-->CHAVE_NB1
  QUADRO_INFERIOR-->NB2(No-Break 2 - 10KVA)
  QUADRO_INFERIOR-->CHAVE_NB2
  QUADRO_INFERIOR-->AR_CONDICIONADO(Ar Condicionado)
  QUADRO_INFERIOR-->Bombas_Drenagem
  QUADRO_INFERIOR-->Iluminacao
  NB1-->CHAVE_NB1(Chave NB1)
  NB2-->CHAVE_NB2(Chave NB2)
  CHAVE_NB1-->QUADRO1(Quadro 1)
  CHAVE_NB2-->QUADRO2(Quadro 2)

  subgraph sala_servidores

    QUADRO1-->Salas
    QUADRO1-->Servidores
    QUADRO1-->QUADRO3(Quadro 3)
    QUADRO2==>QUADRO3
    QUADRO2==>Servidores

  end
```

```mermaid
graph TD
  QUADRO1(Quadro 1)-->CHAVEAMENTO_AUTOMATICO
  QUADRO2(Quadro 2)==>CHAVEAMENTO_AUTOMATICO
  QUADRO1-->CHAVE2(Chave 2)
  QUADRO2==>CHAVE2

  subgraph quadro3
    CHAVEAMENTO_AUTOMATICO-->CHAVE1(Chave 1)


    CHAVE2-->CHAVE1

    CHAVE1-->SWITCH_USUARIOS(Switch Usuarios)
    SWITCH_USUARIOS-->IVAN_PAULO(Ivan e Paulo)
    CHAVE1-->Equipamentos

    Equipamentos-->RACK_PEQUENO(Rack Pequeno)
    Equipamentos-->SWITCHES_RACKS(Switches Racks)
  end
```# 
***
