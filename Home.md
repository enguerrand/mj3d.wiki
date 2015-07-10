# Example Screenshot
Example of what can be done with this library:
![3d landscape created with mj3d](http://rochefort.de/mj3d/mj3d_screenshot_v1.0.png)

# Code to build what's shown on the example screenshot
Find the code for the two classes needed for this sample below:

## Main class
This class builds the application window and contains some code for keyboard shortcuts that allow for movement in the 3D environment

	package main;
	
	import java.awt.Color;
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
			boolean fog = true;
			boolean wireframe = false;
			boolean mergeEdges = true;
			Color backgroundColor = new Color(170,185,215);
			float ambientLight = 0.2f;
			int repeatCount = 5;
			MJ3DMap map = MapFactory.getMap(seed, detail, mergeEdges, backgroundColor, fog, wireframe, ambientLight, repeatCount);
			this.camera = new MJ3DCamera(map);
			this.camera.setMaxTriadDistance(3000f);
			this.camera.setPos(new MJ3DVector(0,-500,200));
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


## Map Building
The below class is an example of how to build an instance of MJ3DMap and contains the code to actually create the landscape.
The code is slightly more complex than it actually would have to be in order to show how different terrains can be assembled to one large terrain using the preseed and merge methods.

	package main;

	import java.awt.Color;
	import java.util.ArrayList;
	import java.util.List;

	import de.rochefort.mj3d.math.MJ3DVector;
	import de.rochefort.mj3d.objects.MJ3DObject;
	import de.rochefort.mj3d.objects.maps.MJ3DMap;
	import de.rochefort.mj3d.objects.maps.MJ3DMapBuilder;
	import de.rochefort.mj3d.objects.primitives.MJ3DPoint3D;
	import de.rochefort.mj3d.objects.terrains.EdgeType;
	import de.rochefort.mj3d.objects.terrains.MJ3DDiamondSquareTerrain;

	public class MapFactory {
		public static MJ3DMap getMap(long seed, int detail, boolean mergeEdges, Color backgroundColor, boolean fogEffect, boolean wireframe, float ambientLight, int repeatCount){
			return MJ3DMapBuilder.newBuilder()
					.setFoggy(fogEffect)
					.setWireframe(wireframe)
					.setBackgroundColor(backgroundColor)
					.addObjects(getTerrains(seed, detail, mergeEdges, ambientLight, repeatCount))
					.build();
		
		
		}

		private static List<MJ3DObject> getTerrains(long seed, int detail, boolean mergeEdges, float ambientLight, int repeatCountPerDirection) {
			List<MJ3DObject> objects = new ArrayList<MJ3DObject>();
			int sealevel = 100;
			Color earthColor = new Color(10, 105, 10);
			int seaColorDeep=new Color(0, 0, 35).getRGB();
			int seaColorShallow=new Color(30, 30, 135).getRGB();
			MJ3DDiamondSquareTerrain[][] terrains = new MJ3DDiamondSquareTerrain[repeatCountPerDirection][repeatCountPerDirection];
			for(int i=0; i<repeatCountPerDirection; i++){
				for(int j=0; j<repeatCountPerDirection; j++){
					MJ3DDiamondSquareTerrain terrain = new MJ3DDiamondSquareTerrain(seed++, 1000, detail, 0.35f, 300, earthColor, sealevel, seaColorDeep, seaColorShallow,ambientLight);
					terrains[i][j]=terrain;
					if(i>0){
						List<MJ3DPoint3D> preseedList=terrains[i-1][j].getEdgePoints(EdgeType.SOUTH);
						for(int k=0; k<preseedList.size(); k++){
							int c = preseedList.get(k).getTerrainPointCol(terrains[i-1][j]);
							terrain.preSeed(0, c, preseedList.get(k).getZ());
						}
					}
					if(j>0){
						List<MJ3DPoint3D> preseedList=terrains[i][j-1].getEdgePoints(EdgeType.EAST);
						for(int k=0; k<preseedList.size(); k++){
							int r = preseedList.get(k).getTerrainPointRow(terrains[i][j-1]);
							terrain.preSeed(r, 0, preseedList.get(k).getZ());
						}
					}
					terrain.create(false);
					terrain.translate(new MJ3DVector(i*1000,j*1000,0));
					if(i>0){
						terrain.merge(terrains[i-1][j], EdgeType.NORTH, EdgeType.SOUTH);
					}
					if(j>0){
						terrain.merge(terrains[i][j-1], EdgeType.WEST, EdgeType.EAST);
					}
					objects.add(terrain);
				}
			}
			return objects;
		}
	}