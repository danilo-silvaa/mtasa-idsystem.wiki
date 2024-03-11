# getPlayerIdByElement
- Obtém o ID associado ao elemento do jogador.

```
int getPlayerIdByElement(element player)
```

| Argumentos | Descrição                                                                                                   |
| :----------| :---------------------------------------------------------------------------------------------------------- |
| **player** | O elemento do jogador para o qual deseja-se obter o ID.                                                     |

**Retorna:** Retorna o ID do jogador se o elemento for válido e possuir um ID; caso contrário, retorna nil.






# getPlayerElementById
- Obtém o elemento do jogador associado ao ID.

```
element getPlayerElementById(int id)
```

| Argumentos | Descrição                                                                                                   |
| :----------| :---------------------------------------------------------------------------------------------------------- |
| **id** 	 | O ID do jogador para o qual deseja-se obter o elemento do jogador.                                  		   |

**Retorna:** Retorna o elemento do jogador se o ID for válido e o jogador existir; caso contrário, retorna nil.






# getPlayerIdByAccountName
- Obtém o ID do jogador pelo nome da conta.

```
int getPlayerIdByAccountName(string accountName)
```

| Argumentos		 | Descrição                                                                                                   |
| :----------------- | :---------------------------------------------------------------------------------------------------------- |
| **accountName** 	 | O nome da conta do jogador para o qual deseja-se obter o ID.                                      		   |

**Retorna:** Retorna o ID do jogador se o nome da conta for válido e a conta existir; caso contrário, retorna nil.



# getAccountNameById
- Obtém o nome da conta do jogador pelo ID.

```
string getAccountNameById(int id)
```

| Argumentos | Descrição                                                                                                   |
| :----------| :---------------------------------------------------------------------------------------------------------- |
| **id** 	 | O ID do jogador para o qual deseja-se obter o nome da conta.                                                |

**Retorna:** Retorna o nome da conta se o ID for válido e a conta existir; caso contrário, retorna nil.


Sistema de ID para mtasa