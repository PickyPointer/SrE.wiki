# Setting up the server
This is relatively straightforward

1. Install the Apache server
2. Start the server
3. Move the new_plotter html code so the server can see it

`bash
>sudo apt-get install apache2
>sudo systemctl start apache2
>sudo cp ~/GitRepo/SrE/labrad_tools/plotter/html/new_plotter.html /var/www/html/new_plotter
`