# Atividade_prof_Rodrigo
fun classificarIdade(idade: Int): String {
    return when {
        idade < 0 -> "Idade inválida."
        idade <= 12 -> "Você é uma criança."
        idade <= 17 -> "Você é um adolescente."
        else -> "Você é um adulto."
    }
}

fun recomendarFilmes(idade: Int): String {
    return when {
        idade < 0 -> "Idade inválida."
        idade <= 12 -> "Recomendamos filmes infantis."
        idade <= 17 -> "Recomendamos filmes adolescentes."
        else -> "Recomendamos filmes para adultos."
    }
}

fun lerInt(mensagem: String): Int {
    while (true) {
        print(mensagem)
        try {
            return readln().toInt()
        } catch (e: Exception) {
            println("Entrada inválida. Digite um número.")
        }
    }
}

fun main() {
    while (true) {
        println("\n=== MENU DE DESAFIOS ===")
        println("1 - Olá Mundo")
        println("2 - Conhecendo o Utilizador")
        println("3 - Classificador de Idade")
        println("4 - Função Classificadora")
        println("5 - Recomendador de Filmes")
        println("0 - Sair")

        val opcao = lerInt("Escolha uma opção: ")

        when (opcao) {
            1 -> {
                println("Olá, Mundo!")
                println("Bem-vindo ao Kotlin!")
            }

            2 -> {
                print("Informe seu nome: ")
                val nome = readln()
                val idade = lerInt("Informe sua idade: ")
                println("Olá, $nome! Você tem $idade anos.")
            }

            3, 4 -> {
                val idade = lerInt("Informe sua idade: ")
                println(classificarIdade(idade))
            }

            5 -> {
                val idade = lerInt("Informe sua idade: ")
                println(recomendarFilmes(idade))
            }

            0 -> {
                println("Saindo...")
                return
            }

            else -> println("Opção inválida.")
        }
    }
}
