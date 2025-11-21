# Jornada-do-Heroi.PY
Codigo em python


        dano = self.ataque_total()
        print(f"{self.nome} ataca {alvo.nome} causando {dano}!")
        alvo.receber_dano(dano)

  
    # Usar poção
  
    def usar_pocao(self, pocao):
        if pocao not in self.inventario.itens:
            print(f"{pocao.nome} não está no inventário!")
            return
        self.vida += pocao.cura
        print(f"{self.nome} usa {pocao.nome} e recupera {pocao.cura} HP!")
        self.inventario.remover(pocao)

  
    # Verificar se está vivo
   
    def esta_vivo(self):
        return self.vida > 0

  
    # Resumo do personagem
  
    def __str__(self):
        arma = self.arma.nome if self.arma else "Nenhuma"
        return (f"{self.nome} | Vida: {self.vida}/{self.vida_max} | "
                f"Arma: {arma} | Inventário: {self.inventario}")


#  HERÓIS


class Guerreiro(Personagem):
    def __init__(self, nome):
        super().__init__(nome, vida_max=120, ataque_base=15)

    def atacar(self, alvo):
        print(f"{self.nome} desfere um golpe poderoso!")
        super().atacar(alvo)


class Mago(Personagem):
    def __init__(self, nome):
        super().__init__(nome, vida_max=80, ataque_base=10)
        self.poder_magico = 20

    def ataque_total(self):
        return super().ataque_total() + self.poder_magico

    def atacar(self, alvo):
        print(f"{self.nome} conjura uma magia arcana!")
        super().atacar(alvo)


class Arqueiro(Personagem):
    def __init__(self, nome):
        super().__init__(nome, vida_max=90, ataque_base=12)
        self.precisao = 5

    def ataque_total(self):
        return super().ataque_total() + self.precisao

    def atacar(self, alvo):
        print(f"{self.nome} dispara uma flecha precisa!")
        super().atacar(alvo)



#  MONSTROS


class Monstro:
    def __init__(self, nome, vida, ataque):
        self.nome = nome
        self.vida = vida
        self.ataque = ataque

    def __str__(self):
        return f"{self.nome} | Vida: {self.vida} | Ataque: {self.ataque}"

    def atacar(self, alvo):
        print(f"{self.nome} ataca {alvo.nome} causando {self.ataque}!")
        alvo.receber_dano(self.ataque)

    def receber_dano(self, dano):
        self.vida = max(0, self.vida - dano)
        print(f"{self.nome} recebeu {dano} de dano (Vida: {self.vida})")

    def esta_vivo(self):
        return self.vida > 0


# Fábrica de Goblin
def criar_goblin():
    return Monstro("Goblin", vida=30, ataque=5)


# Monstro 
class Orc(Monstro):
    def atacar(self, alvo):
        critico = random.random() < 0.25
        dano = self.ataque * (2 if critico else 1)
        if critico:
            print("O ORC DESFERIU UM GOLPE CRÍTICO!!!")
        print(f"{self.nome} ataca {alvo.nome} causando {dano}!")
        alvo.receber_dano(dano)



#  HABILIDADES


class Habilidade(ABC):
    @abstractmethod
    def usar(self, atacante, alvo):
        pass


class AtaqueForte(Habilidade):
    def usar(self, atacante, alvo):
        dano = atacante.ataque_total() + 10
        print(f"{atacante.nome} usa ATAQUE FORTE causando {dano}!")
        alvo.receber_dano(dano)


class BolaDeFogo(Habilidade):
    def usar(self, atacante, alvo):
        dano = 25 + random.randint(1, 10)
        print(f"{atacante.nome} lança BOLA DE FOGO causando {dano}!")
        alvo.receber_dano(dano)



#  BATALHA — Solo e Equipes


class Batalha:
    def __init__(self, equipe1, equipe2):
        self.e1 = equipe1
        self.e2 = equipe2

    def vivos(self, equipe):
        return [x for x in equipe if x.esta_vivo()]

    def iniciar(self):
        turno = 1
        while self.vivos(self.e1) and self.vivos(self.e2):
            print(f"\n======== TURNO {turno} ========")

            # ataque da equipe 1
            a1 = random.choice(self.vivos(self.e1))
            d1 = random.choice(self.vivos(self.e2))
            a1.atacar(d1)

            if not self.vivos(self.e2):
                break

            # ataque da equipe 2
            a2 = random.choice(self.vivos(self.e2))
            d2 = random.choice(self.vivos(self.e1))
            a2.atacar(d2)

            turno += 1

        print("\n======= RESULTADO FINAL =======")
        if self.vivos(self.e1):
            print("Equipe 1 venceu!")
        else:
            print("Equipe 2 venceu!")



#  EXEMPLO 


if __name__ == "__main__":
    # Criando heróis
    g = Guerreiro("Thorin")
    m = Mago("Merlin")
    a = Arqueiro("Legolas")

    # Criando armas
    espada = Arma("Espada Longa", 10)
    cajado = Arma("Cajado Mágico", 8)

    # Equipando
    g.arma = espada
    m.arma = cajado

    # Adicionando habilidades
    g.habilidades.append(AtaqueForte())
    m.habilidades.append(BolaDeFogo())

    # Poções
    pocao = Pocao("Poção de Vida", 40)
    g.inventario.adicionar(pocao)

    # Monstros
    goblin = criar_goblin()
    orc = Orc("Orc Brutal", 60, 12)

    # Exemplo de batalha em equipe
    batalha = Batalha([g, m, a], [goblin, orc])
    batalha.iniciar()
