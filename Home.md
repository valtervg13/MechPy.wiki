# Introdução

Mechpy é um conjunto de métodos para execução de cálculos comuns da prática da engenharia mecânica, sobretudo na área de design de elementos de máquinas.

# Primeiros Passos 

##Instalação

A biblioteca MechPy pode ser instalada através do comando

`pip install MechEngPy`

##Utilização

Para utilizar a biblioteca importe diretamente um dos módulos especializados.

`from MechEngPy.ComponentDesign import Gears`

Em seguida, chame um dos métodos ou classes do módulo, conforme a nescssidade.

    from MechEngPy.ComponentDesign import Gears

    gear = Gears.spurAGMA(...)

    pinion_stress = gear.bending_stress_p()

Uma lista com todas os módulos disponíveis é encontrada nas [[referências da API|Referências da API]]