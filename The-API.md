# API
The API is still in early development, it needs to be polished and have more options, then I explain how to use it. This tutorial is incomplete, any help to complete is appreciated.
## Dev with Voxel

Voxel first need to import as if it were a library, then we create a class called "Main" and extend "Mod", this class should not be in any package.
### Example Code
`

public class Main extends Mod {

	private static int id;

	public static void mod() {
		id = API.getLastID();
		API.registerMod(id, new Main());
	}

	@Override
	public void init() {
		System.out.println("jLharing");
	}

	@Override
	public void postInit() {
		System.out.println("jCout");
	}

	@Override
	public void preInit() {
		System.out.println("jPablo");
	}

	@Override
	public String getName() {
		return "JNames";
	}

	@Override
	public int getID() {
		return id;
	}

}

`
## What can be done
Currently you can register blocks, including its texture and model,
the textures and model has to be stored in another class.
### Example Code Block
`

public class BlockGrass extends Block {

	@Override
	public byte getId() {
		return 2;
	}

	@Override
	public Entity getFaceUp(Vector3f pos) {
		return new Entity(BlocksResources.cubeGrassUP, pos, 0, 0, 0, 1);
	}

	@Override
	public Entity getFaceDown(Vector3f pos) {
		return new Entity(BlocksResources.cubeGrassDOWN, pos, 0, 0, 0, 1);
	}

	@Override
	public Entity getFaceEast(Vector3f pos) {
		return new Entity(BlocksResources.cubeGrassEAST, pos, 0, 0, 0, 1);
	}

	@Override
	public Entity getFaceWest(Vector3f pos) {
		return new Entity(BlocksResources.cubeGrassWEST, pos, 0, 0, 0, 1);
	}

	@Override
	public Entity getFaceNorth(Vector3f pos) {
		return new Entity(BlocksResources.cubeGrassNORTH, pos, 0, 0, 0, 1);
	}

	@Override
	public Entity getFaceSouth(Vector3f pos) {
		return new Entity(BlocksResources.cubeGrassSOUTH, pos, 0, 0, 0, 1);
	}

	@Override
	public WaterTile getWaterTitle(Vector3f pos) {
		return null;
	}

}


`

### Example code Full
This is the final code to add a block.


`

public class Main extends Mod {

	private static int id;
        public void BlockGrass grass = new BlockGrass();

	public static void mod() {
		id = API.getLastID();
		API.registerMod(id, new Main());
	}

	@Override
	public void init() {
		System.out.println("jLharing");
        BlockResources.loadData(); //This loads all textures and models
	}

	@Override
	public void postInit() {
		System.out.println("jCout");
        API.registerBlock(grass.getID(), grass); //Register the block with an id
	}

	@Override
	public void preInit() {
		System.out.println("jPablo");
	}

	@Override
	public String getName() {
		return "JNames";
	}

	@Override
	public int getID() {
		return id;
	}

}

`
