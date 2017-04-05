## Drawing surface ##

Usualy you can create only one instance of Game Engine i call it often manager (instance of Manager).
The game is meant to be drawn in the main form (form1) itself when dealing with a game need a simple interaction and leff front end user controls, like Shoot-em-all, racing ...

In the other hand, if your game is more advanced, with a hud, menu, drawing surface you still can use one instance of Manager but you need to organize sections to avoir any confusion or delete a range of object needed in another context.
In that case beter to devide your game in different sections, meaning many instance of game engine "Manager"

Assuming you draw a RPG game, probably you need a surface to draw your map + a section to draw a hud + a section for menu.
*Drawing surface could be drawn in the main Form but the issue is that you only need a portion of the form not all of it as there is a space for the hud, remember and maybe for the left menu too, so you dont want the hud to hide some area of your map or maybe the map could hide your hud depending on the z-order your 3 sections (map, hud, menu).

So we need to use another CONTROL rather than the mainform, and the best of me is a conteiner "Panel".
Then you just need to resize your panel called "MapPanel" or whatever to occupied all the form except the hud and menu (left side or right side).

0- Resize your form with a Width = 500, height = 500

1- We need to create a Panel for map and an instance of Manager to handle graphics inside that panel 

---------------------------------------------

#region

 Panel MapPanel = new Panel();

 MapPanel.Location = new Point(0, 0);

 MapPanel.Name = "MapPanel";

 MapPanel.Size = new Size(450, 300);

 this.Controls.Add(MapPanel);                  // add the panel control to the mainForm controls Child

 #endregion


#region mapManager

Manager mapManager = new Manager(MapPanel, "mapManager");

mapManager.Background = Color.Blue;

#endregion
---------------------------------------------

2- We must create a new pane for our hud and a new manager for this

------------------------------------------------

#region hud panel

Panel hudPanel = new Panel();

hudPanel.Location = new Point(0, this.Height - 200);

hudPanel.Name = "hudPanel";

hudPanel.Size = new Size(500, 200);

this.Controls.Add(hudPanel);                  // add the panel control to the mainForm controls Child

#endregion


#region mapManager

Manager hudManager = new Manager(hudPanel, "hudManager");

#endregion

---------------------------------------------------

3- third section for menu

-------------------------------------

#region rightMenu panel

Panel rightMenuPanel = new Panel();

rightMenuPanel.Location = new Point(0, this.Height - 200);

rightMenuPanel.Name = "rightMenuPanel";

rightMenuPanel.Size = new Size(500, 200);

this.Controls.Add(rightMenuPanel);                  // add the panel control to the mainForm controls Child

#endregion


#region rightMenuManager

Manager rightMenuManager = new Manager(rightMenuPanel, "rightMenuManager");

#endregion
--------------------------------------

all Code "remember that my solution name could be different than yours" : 

---------------------------------------

using MELHARFI;

using System;

using System.Drawing;

using System.Windows.Forms;

namespace test

{

    public partial class Form1 : Form

    {

        //public static Manager manager;

        public Form1()

        {

            InitializeComponent();

        }

        private void Form1_Load(object sender, EventArgs e)

        {

            #region map panel

            Panel MapPanel = new Panel();

            MapPanel.Location = new Point(0, 0);

            MapPanel.Name = "MapPanel";

            MapPanel.Size = new Size(450, 300);

            this.Controls.Add(MapPanel);                  // add the panel control to the mainForm controls Child

            #endregion


            #region mapManager

            Manager mapManager = new Manager(MapPanel, "mapManager");

            mapManager.Background = Color.Blue;

            #endregion


            #region hud panel

            Panel hudPanel = new Panel();

            hudPanel.Location = new Point(0, 300);

            hudPanel.Name = "hudPanel";

            hudPanel.Size = new Size(500, 200);

            this.Controls.Add(hudPanel);                  // add the panel control to the mainForm controls Child

            #endregion


            #region mapManager

            Manager hudManager = new Manager(hudPanel, "hudManager");

            hudManager.Background = Color.Gray;

            #endregion


            #region rightMenu panel

            Panel rightMenuPanel = new Panel();

            rightMenuPanel.Location = new Point(450, 0);

            rightMenuPanel.Name = "rightMenuPanel";

            rightMenuPanel.Size = new Size(50, 300);

            this.Controls.Add(rightMenuPanel);                  // add the panel control to the mainForm controls Child

            #endregion


            #region rightMenuManager

            Manager rightMenuManager = new Manager(rightMenuPanel, "rightMenuManager");

            rightMenuManager.Background = Color.Red;

            #endregion

        }

    }

}

------------------------------------------


## Flickering controls issue
If you make attention of your form i think you are going to see some flickering in your panels, especially if you add a picture, so to do so let's add a picture

---------------------------------------

using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using MELHARFI;
using static MELHARFI.Manager;

namespace test
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            InitializeComponent();


            #region map panel

            Panel MapPanel = new Panel();

            MapPanel.Location = new Point(0, 0);

            MapPanel.Name = "MapPanel";

            MapPanel.Size = new Size(450, 300);

            this.Controls.Add(MapPanel);                  // add the panel control to the mainForm controls Child

            #endregion


            #region mapManager

            Manager mapManager = new Manager(MapPanel, "mapManager");

            mapManager.Background = Color.Blue;

            #endregion


            #region hud panel

            Panel hudPanel = new Panel();

            hudPanel.Location = new Point(0, 300);

            hudPanel.Name = "hudPanel";

            hudPanel.Size = new Size(500, 200);

            this.Controls.Add(hudPanel);                  // add the panel control to the mainForm controls Child

            #endregion


            #region mapManager

            Manager hudManager = new Manager(hudPanel, "hudManager");

            hudManager.Background = Color.Gray;

            #endregion


            #region rightMenu panel

            Panel rightMenuPanel = new Panel();

            rightMenuPanel.Location = new Point(450, 0);

            rightMenuPanel.Name = "rightMenuPanel";

            rightMenuPanel.Size = new Size(50, 300);

            this.Controls.Add(rightMenuPanel);                  // add the panel control to the mainForm controls Child

            #endregion


            #region rightMenuManager

            Manager rightMenuManager = new Manager(rightMenuPanel, "rightMenuManager");

            rightMenuManager.Background = Color.Red;

            #endregion

            Bmp obj1 = new Bmp(@"c:\1.png", new Point(100, 50), "obj1", TypeGfx.Bgr, true, mapManager);

            mapManager.BackgroundLayer.Add(obj1);

            Bmp obj2 = new Bmp(@"c:\1.png", new Point(200, 60), "obj2", TypeGfx.Bgr, true, mapManager);

            mapManager.BackgroundLayer.Add(obj2);

            Bmp obj3 = new Bmp(@"c:\1.png", new Point(300, 60), "obj3", TypeGfx.Bgr, true, mapManager);
            
            mapManager.BackgroundLayer.Add(obj3);

        }

    }
}

-------------------------------------

As you can see the pictures flicker many time,

The issue can from the variable DoubleBuffering which deactivated