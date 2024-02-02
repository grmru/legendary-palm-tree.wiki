Changed in obsidian


		public abstract class Entity
		{
		public Entity(string _n, char _c, int _x = 0, int _y = 0){
		this.character = _c;
		this.itemName = _n;
		this.X = _x;
		this.Y = _y;
		}
 
		public string itemName { get; set; } = "";
		public char character { get; set; } = '_';
		public int X { get; set; } = 0;
		public int Y { get; set; } = 0;
		
		public abstract void Do();
		
		}