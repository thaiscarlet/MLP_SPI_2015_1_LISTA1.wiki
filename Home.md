Welcome to the MLP_SPI_2015_1_LISTA1 wiki!
QUESTÃO 1

public final class FabricaDeCarros {
	private static final FabricaDeCarros INSTANCE = new FabricaDeCarros();
	private static final String Teste = "Ols singlrTon";

	private static final String SingleTon = "Esse eu vejo de fora";

	private FabricaDeCarros() {
		// khan academi
	}

	public static FabricaDeCarros getInstance() {
		return INSTANCE;
	}

	public static void Ligar() {
		System.out.println("Ligar");
	}

	public static void Desligar() {
		System.out.println("Desligar");
	}

	public static void main(String[] args) {
		FabricaDeCarros.getInstance();

	}

}