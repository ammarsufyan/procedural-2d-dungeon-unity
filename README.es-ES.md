

# Mazmorra 2D Procedural en Unity
Utilizando recorrido aleatorio y partición binaria de espacio para crear una mazmorra 2D procedural en Unity

## Cómo hacerlo:
- Clona el repositorio
- Abre Unity
- Ve a assets -> import package -> custom package

![image](https://raw.githubusercontent.com/ammarsufyan/procedural-2d-dungeon-unity/main/Screenshot/ImportPackage.png)

- Importa el archivo 00_StarterProjectAssets.unitypackage
### Generadores
- Selecciona el generador 
- RandomWalkDungeonGenerator -> Genera solo salas aleatorias sin corredores
- CorridorFirstDungeonGenerator -> Genera salas y corredores aleatorios
- RoomFirstDungeonGenerator -> Genera salas aleatorias (recorrido aleatorio) y corredores usando partición binaria de espacio

![image](https://raw.githubusercontent.com/ammarsufyan/procedural-2d-dungeon-unity/main/Screenshot/SelectTheGenerator.png)

- Edita el parámetro del generador (ej. RoomFirstDungeonGenerator)

![image](https://raw.githubusercontent.com/ammarsufyan/procedural-2d-dungeon-unity/main/Screenshot/EditTheParametersGenerator.png)


### Crear nuevos parámetros (ej. BigDungeon, SmallDungeon, etc.)
- Haz clic derecho en Project en Data Folders -> Create -> PCG -> RandomWalkData

![image](https://raw.githubusercontent.com/ammarsufyan/procedural-2d-dungeon-unity/main/Screenshot/CreateParameters.png)

- Una vez creado el archivo, puedes cambiar su nombre

![image](https://raw.githubusercontent.com/ammarsufyan/procedural-2d-dungeon-unity/main/Screenshot/CreateParameters_3.png)

- Finalmente, edita los parámetros y selecciona de forma aleatoria en cada iteración para obtener una posición de inicio diferente

![image](https://raw.githubusercontent.com/ammarsufyan/procedural-2d-dungeon-unity/main/Screenshot/CreateParameters_2.png)


## Herramientas:
- Unity 2020.3.25f1 (Licencia Personal)
- Visual Studio o Visual Studio Code

## Recursos:
- https://pixel-poem.itch.io/dungeon-assetpuck

## Resultados:
### Sala de Recorrido Aleatorio:
![image](https://raw.githubusercontent.com/ammarsufyan/procedural-2d-dungeon-unity/main/Screenshot/RandomWalk.png)

### Sala de Recorrido Aleatorio + Corredor:
![image](https://raw.githubusercontent.com/ammarsufyan/procedural-2d-dungeon-unity/main/Screenshot/RandomWalkCorridors.png)

### Partición Binaria de Espacio:
![image](https://raw.githubusercontent.com/ammarsufyan/procedural-2d-dungeon-unity/main/Screenshot/BinarySpacePartitioning.png)

### Partición Binaria de Espacio + Recorrido Aleatorio (salas):
![image](https://raw.githubusercontent.com/ammarsufyan/procedural-2d-dungeon-unity/main/Screenshot/BinarySpacePartitioningAndRandomWalk.png)

## Créditos:
Gracias a [Sunny Valley Studio](https://www.youtube.com/c/SunnyValleyStudio)
