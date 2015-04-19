# Example Screenshot
Example of what can be done with this library:
![3d landscape created with mj3d](http://rochefort.de/mj3d/mj3d_screenshot.png)

# Code to build what's shown on the example screenshot
Find the code for the two classes needed for this sample below:

## Main class
This class builds the application window and contains some code for keyboard shortcuts that allow for movement in the 3D environment

`
	package main;
	
	import java.awt.Dimension;
	import java.awt.GridLayout;
	import java.awt.Point;
	import java.awt.event.ActionEvent;
	import java.awt.event.KeyEvent;
	
	import javax.swing.AbstractAction;
	import javax.swing.JComponent;
	import javax.swing.JFrame;
	import javax.swing.JPanel;
	import javax.swing.KeyStroke;
	
	import de.rochefort.mj3d.math.MJ3DVector;
	import de.rochefort.mj3d.objects.maps.MJ3DMap;
	import de.rochefort.mj3d.view.MJ3DCamera;
	import de.rochefort.mj3d.view.MJ3DView;
	
	public class MainWindow extends JFrame {
		private static final long serialVersionUID = 1L;
		private static final float DELTA_TRANS=10;
		private static final float DELTA_ROT=(float)Math.PI/20.0f;
		private MJ3DView view;
		private MJ3DCamera camera;
	
		public MainWindow() {
			super("3D World");
			this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
			Dimension screenSize = getToolkit().getScreenSize();
			setLocation(new Point((int) (screenSize.width * 0.2),
					(int) (screenSize.height * 0.1)));
			setSize(500,500);
			loadViewerDesign();
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke(KeyEvent.VK_RIGHT, 0), "keyRight");
		 	view.getActionMap().put("keyRight", new YawRightAction());
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke(KeyEvent.VK_LEFT, 0), "keyLeft");
		 	view.getActionMap().put("keyLeft", new YawLeftAction());
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke(KeyEvent.VK_NUMPAD2, 0), "numPad2");
		 	view.getActionMap().put("numPad2", new PitchUpAction());
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke(KeyEvent.VK_NUMPAD8, 0), "numPad8");
		 	view.getActionMap().put("numPad8", new PitchDownAction());
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke(KeyEvent.VK_NUMPAD4, 0), "numPad4");
		 	view.getActionMap().put("numPad4", new RollRightAction());
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke(KeyEvent.VK_NUMPAD6, 0), "numPad6");
		 	view.getActionMap().put("numPad6", new RollLeftAction());
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke(KeyEvent.VK_UP, 0), "keyUp");
		 	view.getActionMap().put("keyUp", new upAction());
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke(KeyEvent.VK_DOWN, 0), "keyDown");
		 	view.getActionMap().put("keyDown", new downAction());
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke('a'), "keyStrafeLeft");
		 	view.getActionMap().put("keyStrafeLeft", new strafeLeftAction());
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke('s'), "keyStrafeRight");
		 	view.getActionMap().put("keyStrafeRight", new strafeRightAction());
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke('e'), "keyMoveUp");
		 	view.getActionMap().put("keyMoveUp", new moveUpAction());
		 	view.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke('d'), "keyMoveDown");
		 	view.getActionMap().put("keyMoveDown", new moveDownAction());
		 	this.setVisible(true);
			view.initialize();
			this.validate();
		 	this.repaint();
		}
	
		private void loadViewerDesign() {
			JPanel viewerMainPanel = new JPanel();
	
			viewerMainPanel.setLayout(new GridLayout(1, 1));
			long seed=8;
			int detail=6; 
			boolean fog = false;
			boolean mergeEdges = true;
			MJ3DMap map = new TestMap(seed, detail, mergeEdges, fog, 0.2f, 2);
			this.camera = new MJ3DCamera(map);
			this.camera.setMaxTriadDistance(2500f);
			this.camera.setPos(new MJ3DVector(0,0,200));
			view = new MJ3DView(this, map, camera);
			viewerMainPanel.add(view); // put viewer on main panel
			this.setContentPane(viewerMainPanel);
			viewerMainPanel.requestFocusInWindow();
		}
		
		public static void main(String[] args) {
			new MainWindow();
		}
		
		class PitchUpAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
		    public void actionPerformed(ActionEvent event) {
		    	camera.incrementPitch(DELTA_ROT);
				repaint();	
		    }
		}
		
		class PitchDownAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
		    public void actionPerformed(ActionEvent event) {
		    	camera.incrementPitch(-DELTA_ROT);
				repaint();	
		    }
		}	
		
		
		class RollLeftAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
		    public void actionPerformed(ActionEvent event) {
		    	camera.incrementRoll(DELTA_ROT);
				repaint();	
		    }
		}
		
		class RollRightAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
		    public void actionPerformed(ActionEvent event) {
		    	camera.incrementRoll(-DELTA_ROT);
				repaint();	
		    }
		}	
		
		class YawLeftAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
			public void actionPerformed(ActionEvent event) {
				camera.incrementYaw(-DELTA_ROT);
				repaint();	
			}
		}
		
		class YawRightAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
			public void actionPerformed(ActionEvent event) {
				camera.incrementYaw(DELTA_ROT);
				repaint();	
			}
		}	
	
		class upAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
		    public void actionPerformed(ActionEvent event) {
		    	camera.incrementX(DELTA_TRANS);
				repaint();	
		    }
		}
		
		class downAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
		    public void actionPerformed(ActionEvent event) {
		    	camera.incrementX(-DELTA_TRANS);
				repaint();	
		    }
		}
		
		class strafeLeftAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
		    public void actionPerformed(ActionEvent event) {
		    	camera.incrementY(-DELTA_TRANS);
				repaint();	
		    }
		}
		
		class strafeRightAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
		    public void actionPerformed(ActionEvent event) {
		    	camera.incrementY(DELTA_TRANS);
				repaint();	
		    }
		}
		
		class moveUpAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
			public void actionPerformed(ActionEvent event) {
				camera.incrementZ(-DELTA_TRANS);
				repaint();	
			}
		}
		
		class moveDownAction extends AbstractAction 
		{
			private static final long serialVersionUID = 100;
			public void actionPerformed(ActionEvent event) {
				camera.incrementZ(DELTA_TRANS);
				repaint();	
			}
		}
		
	}
`

## Map implementation
The below class is an implementation the interface MJ3DMap and contains the code to actually build the landscape.

`
	package main;
	
	import java.awt.Color;
	import java.util.ArrayList;
	import java.util.LinkedList;
	import java.util.List;
	
	import de.rochefort.mj3d.math.MJ3DVector;
	import de.rochefort.mj3d.objects.MJ3DObjectCompound;
	import de.rochefort.mj3d.objects.maps.MJ3DMap;
	import de.rochefort.mj3d.objects.primitives.MJ3DTriad;
	import de.rochefort.mj3d.objects.terrains.MJ3DDiamondSquareTerrain;
	import de.rochefort.mj3d.view.MJ3DViewingPosition;
	
	public class TestMap implements MJ3DMap {
		private int bg;
		private LinkedList<MJ3DObjectCompound> objects = new LinkedList<MJ3DObjectCompound>();
		private float minX;
		private float maxX;
		private float minY;
		private float maxY;
		private float minZ;
		private float maxZ;
		private boolean foggy;
		private MJ3DVector[] pointsArray;
		private int[][] triadPointsArray;
		private int[] triadColorsArray;
		private int[] pointColorsArray;
	
		public TestMap(long seed, int detail, boolean mergeEdges, boolean fogEffect, float ambientLight, int repeatCount) {
			this.foggy=fogEffect;
			
			minX=0;
			maxX=1000;
			minY=0;
			maxY=1000;
			
			minZ=-10250;
			maxZ=100050;
			int sealevel = 100;
			bg = new Color(170,185,215).getRGB();
			Color earthColor = new Color(10, 105, 10);
			int seaColorDeep=new Color(0, 0, 35).getRGB();
			int seaColorShallow=new Color(30, 30, 135).getRGB();
			/*
			 *  Alternative colorscheme
			 */
	//		bg = new Color(185,165,165).getRGB();
	//		Color earthColor = new Color(60, 60, 60);
	//		int seaColorDeep=Color.ORANGE.darker().getRGB();
	//		int seaColorShallow=new Color(135, 30, 30).getRGB(); 
			
			MJ3DDiamondSquareTerrain terrain = new MJ3DDiamondSquareTerrain(seed, 1000, detail, 0.35f, 300, earthColor, sealevel, seaColorDeep, seaColorShallow,ambientLight);
			terrain.create(true);
			objects.add(terrain);
			List<MJ3DDiamondSquareTerrain> terrains = new ArrayList<MJ3DDiamondSquareTerrain>();
			terrains.add(terrain);
			int min = -repeatCount;
			int max = -min + 1;
			for(int i=min; i<max; i++){
				for(int j=min; j<max; j++){
					if(i==0 && j==0){
						continue;
					}
					MJ3DDiamondSquareTerrain terrain1 = terrain.createCopy();
					terrain1.translate(new MJ3DVector(i*1000,j*1000,0));
					objects.add(terrain1);
					if(mergeEdges){
						for(MJ3DDiamondSquareTerrain destTerr : terrains){
							terrain1.mergeEdges(destTerr);
						}
						terrains.add(terrain1);
					}
				}
			}
	
			List<MJ3DVector> pointsList = new ArrayList<MJ3DVector>();
			List<MJ3DTriad> triadList = new ArrayList<MJ3DTriad>();
			for(MJ3DObjectCompound obj: objects){
				pointsList.addAll(obj.getPoints());
				triadList.addAll(obj.getTriads());
			}
			pointsArray = new MJ3DVector[pointsList.size()];
			pointColorsArray = new int[pointsList.size()];
			triadPointsArray = new int[triadList.size()][3] ;
			triadColorsArray = new int[triadList.size()] ;
			int[] pointsRedArray = new int[pointsList.size()] ;
			int[] pointsGreenArray = new int[pointsList.size()] ;
			int[] pointsBlueArray = new int[pointsList.size()] ;
			int[] pointsTriadCountArray = new int[pointsList.size()] ;
			for(int i=0; i<pointsArray.length; i++){
				pointsList.get(i).setIndex(i);
				pointsArray[i]=pointsList.get(i);
			}
			
			for(int triadIndex=0; triadIndex<triadPointsArray.length; triadIndex++){
				triadColorsArray[triadIndex]=triadList.get(triadIndex).getColor().getRGB();
				for(int vertice=0; vertice<3; vertice++){
					int pointIndex = triadList.get(triadIndex).getPoints()[vertice].getIndex();
					triadPointsArray[triadIndex][vertice]=pointIndex;
					pointsRedArray[pointIndex]+=triadList.get(triadIndex).getColor().getRed();
					pointsGreenArray[pointIndex]+=triadList.get(triadIndex).getColor().getGreen();
					pointsBlueArray[pointIndex]+=triadList.get(triadIndex).getColor().getBlue();
					pointsTriadCountArray[pointIndex]++;
				}
			}
			for(int i=0; i<pointColorsArray.length; i++){
				int red = (int)(pointsRedArray[i]/(float)pointsTriadCountArray[i]);
				int green = (int)(pointsGreenArray[i]/(float)pointsTriadCountArray[i]);
				int blue = (int)(pointsBlueArray[i]/(float)pointsTriadCountArray[i]);
				pointColorsArray[i]=(new Color(red, green, blue)).getRGB();
			}
			for(int i=0; i<triadList.size(); i++){
				
				triadColorsArray[i]=triadList.get(i).getColor().getRGB();
				for(int p=0; p<3; p++)
					triadPointsArray[i][p]=triadList.get(i).getPoints()[p].getIndex();
			}
			
		}
	
		@Override
		public List<MJ3DObjectCompound> getObjects(MJ3DViewingPosition viewingPosition) {
			return objects;
		}
	
		@Override
		public int getBackgroundColor(MJ3DViewingPosition viewingPosition) {
			return bg;
		}
	
		@Override
		public float getMinX() {
			return minX;
		}
	
		@Override
		public float getMaxX() {
			return maxX;
		}
	
		@Override
		public float getMinY() {
			return minY;
		}
	
		@Override
		public float getMaxY() {
			return maxY;
		}
	
		@Override
		public float getMinZ() {
			return minZ;
		}
	
		@Override
		public float getMaxZ() {
			return maxZ;
		}
	
		@Override
		public boolean isFoggy() {
			return foggy;
		}
	
		@Override
		public int getPointsCount() {
			return pointsArray.length;
		}
	
		@Override
		public int getTriadCount() {
			return triadPointsArray.length;
		}
	
		@Override
		public MJ3DVector[] getPointsArray() {
			return pointsArray;
		}
	
		@Override
		public int[][] getTriadPointsArray() {
			return triadPointsArray;
		}
	
		@Override
		public int[] getTriadColorsArray() {
			return triadColorsArray;
		}
	
		@Override
		public int[] getPointColorsArray() {
			return pointColorsArray;
		}
	}

`