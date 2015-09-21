# API
La API aun se encuentra en un muy temprano desarrollo, necesita ser pulida y tener mas opciones, aqui explico como usarla. Este tutorial esta incompleto, cualquier ayuda es agradecida.

# Desarrollar con Voxel
Voxel necesita ser importado como si de una libreria se tratase, luego hay que crear un paquete llamado "voxel.api" y una clase llamada "Loader" la cual tiene que extender a "Mod".

### Codigo de ejemplo 
`

import io.github.guerra24.voxel.client.kernel.api.API;
import io.github.guerra24.voxel.client.kernel.api.mod.Mod;

public class Loader extends Mod {

	public void mod() {
		API.registerMod(getID(), this);
	}

	@Override
	public int getID() {
		return API.getLastID();
	}

	@Override
	public String getName() {
		return "XMod";
	}

	@Override
	public void init() {
	}

	@Override
	public void postInit() {
	}

	@Override
	public void preInit() {
	}
	
}


`

## Mod
En esta aparte se lleva a cabo el registro del mod por parte del ModLoader para que pueda ejecutarse.

## Pre Init
Se usa para cargar cosas muy basicas como la configuracion del mod.

## Init
Se usa para la carga de texturas, modelos y la creacion de objetos como bloques.

## Post Init
Se registran los objetos previamente creados a los diferentes modulos de la API.

### Codigo de ejemplo: Bloque
Este es un ejemplo y puede que no funcione en la practica.

`

public class BlockGrass extends Block {

	@Override
	public byte getId() {
		return 9;
	}

	@Override
	public BlockEntity getFaceUp(Vector3f pos) {
		return new BlockEntity(BlocksResources.cubeGrassUP, pos, 0, 0, 0, 1);
	}

	@Override
	public BlockEntity getFaceDown(Vector3f pos) {
		return new BlockEntity(BlocksResources.cubeGrassDOWN, pos, 0, 0, 0, 1);
	}

	@Override
	public BlockEntity getFaceEast(Vector3f pos) {
		return new BlockEntity(BlocksResources.cubeGrassEAST, pos, 0, 0, 0, 1);
	}

	@Override
	public BlockEntity getFaceWest(Vector3f pos) {
		return new BlockEntity(BlocksResources.cubeGrassWEST, pos, 0, 0, 0, 1);
	}

	@Override
	public BlockEntity getFaceNorth(Vector3f pos) {
		return new BlockEntity(BlocksResources.cubeGrassNORTH, pos, 0, 0, 0, 1);
	}

	@Override
	public BlockEntity getFaceSouth(Vector3f pos) {
		return new BlockEntity(BlocksResources.cubeGrassSOUTH, pos, 0, 0, 0, 1);
	}

	@Override
	public WaterTile getWaterTitle(Vector3f pos) {
		return null;
	}

	@Override
	public BlockEntity getSingleModel(Vector3f pos) {
		return null;
	}

}


`

### Codigo de ejemplo: Registrar un bloque
Como se registra un bloque.

`

public class Loader extends Mod {
        
        public void BlockGrass grass = new BlockGrass();

	public void mod() {
		API.registerMod(getID(), this);
	}

	@Override
	public int getID() {
		return API.getLastID();
	}

	@Override
	public String getName() {
		return "XMod";
	}

	@Override
	public void init() {
        BlockResources.loadData();// Se cargan las textras y modelos
	}

	@Override
	public void postInit() {
        WorldAPI.registerBlock(grass.getID(), grass);// Se Registra el bloque a los objetos disponibles
	}

	@Override
	public void preInit() {
	}
	
}


`
