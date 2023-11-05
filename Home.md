Welcome to the DIWinForms wiki!
We need to understand what is the correct way to add the dependency injection to the win forms projects. We have several projects that use WinForms that could use this feature.

* When a new Window is created for new forms

`public Form1(IHelloService helloService)
{
    InitializeComponent();
    // If you need multiple instances of Form2 or you need to initialize it multiple times, then you may get an instance of it like this
    using (var form2 = Program.ServiceProvider.GetRequiredService<Form2>())
    {
        form2.ShowDialog();
    }
}`

* When the current visible form is changed

`private void button1_Click(object sender, System.EventArgs e)
{
    // when you want to change the currently visible form, you can create a new form with the same service instance or a different one
    var form5 = Program.ServiceProvider.GetRequiredService<Form5>();
    form5.ShowDialog();
}`

* When the tab control changes the visible form (similar to the previous case, but there may be nuances?)

` private void tabControl1_SelectedIndexChanged(object sender, System.EventArgs e)
 {
     // Determine the selected tab index and create the corresponding form
     int selectedIndex = tabControl1.SelectedIndex;
     if (selectedIndex == 0)
     {
         // Create a form for the first tab and inject the same service
         using (var form5 = Program.ServiceProvider.GetRequiredService<Form5>())
         {
             //form5.ShowDialog();
         }
     }
     else
     {
         // Create a form for the first tab and inject the same service
         using (var form4 = Program.ServiceProvider.GetRequiredService<Form4>())
         {
             //form4.ShowDialog();
         }
     }
 }`
