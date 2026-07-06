class Fazenda:
    def __init__(self, nome, cultura, area_hectares, producao_total_ton):
        self.nome = nome
        self.cultura = cultura
        self.area_hectares = area_hectares
        self.producao_total_ton = producao_total_ton

    def calcular_produtividade(self):
        """Calcula a produtividade em toneladas por hectare."""
        if self.area_hectares == 0:
            return 0
        return self.producao_total_ton / self.area_hectares

    def avaliar_desempenho(self, meta_ton_por_hectare):
        """Avalia se a fazenda atingiu a meta de produtividade."""
        produtividade = self.calcular_produtividade()
        if produtividade >= meta_ton_por_hectare:
            return f"Alta Produtividade! Meta de {meta_ton_por_hectare} ton/ha superada."
        else:
            return f"Abaixo da Meta. Produtividade atual: {produtividade:.2f} ton/ha."

# --- Simulação de Uso do Sistema ---
if __name__ == "__main__":
    print("--- Sistema de Gestão AgroTech ---")
    
    # Criando instâncias de fazendas
    fazenda_1 = Fazenda(nome="Fazenda Sol Nascente", cultura="Soja", area_hectares=500, producao_total_ton=1800)
    fazenda_2 = Fazenda(nome="Estância Vale Verde", cultura= "Milho", area_hectares=300, producao_total_ton=900)

    # Definindo uma meta de produtividade (ex: 3.2 toneladas por hectare para Soja)
    meta_soja = 3.2
    
    # Exibindo os resultados
    print(f"\nFazenda: {fazenda_1.nome}")
    print(f"Cultura: {fazenda_1.cultura}")
    print(f"Produtividade: {fazenda_1.calcular_produtividade():.2f} toneladas por hectare")
    print(f"Status: {fazenda_1.avaliar_desempenho(meta_soja)}")
    
    print("-" * 30)
    
    print(f"Fazenda: {fazenda_2.nome}")
    print(f"Cultura: {fazenda_2.cultura}")
    print(f"Produtividade: {fazenda_2.calcular_produtividade():.2f} toneladas por hectare")
    print(f"Status: {fazenda_2.avaliar_desempenho(meta_ton_por_hectare=4.0)}")
