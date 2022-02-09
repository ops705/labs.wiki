= LAB PREPARATION =

=== Purpose / Objectives of Lab 4 ===
In this lab, you will set up a basic Apache web server (including some light HTML coding) and supporting iptables firewall rules. You will also set up an IIS-based web server on your Windows Server VM, and learn how to set up port forwarding through your Linux Server VM to allow access to the IIS web server on the Internet.

If you encounter technical issues, please contact your professor via e-mail or in your section's Microsoft Teams group.

=== Minimum Requirements ===
Before beginning, you must have: 
# Successfully completed [[Lab_3 | Lab 3]]
# Watched the Week 5 video lecture
# Read through the Week 5 slides, and have them handy as a reference for concepts
# Your Azure-based Linux VM

= INVESTIGATION 1: Setting Up A Web Server on CentOS =
In this investigation, you'll install the Apache web server package from a Linux repository and set up the service.

== Part 1: Setting Up and Managing the httpd (Apache) Service ==
# From within your Linux server, install the '''httpd''' package.
# Now that the package is installed, it's time to start up the web server. Using systemd commands, start the '''httpd''' service.
# Next, confirm the service has started without any errors. ('''Tip:''' Always check the status of a service you've just modified, whether you're starting, stopping, or restarting it.)
# Finally, check the web server is serving web pages by loading a page locally. Run: <code>curl localhost</code> If you get a bunch of HTML code, you've succeeded! (Curl doesn't render HTML code, so you see it as plain text. This is how we check the web server works without dealing with networking.)
# Remember from our lecture, there's a difference between '''start''' and '''enable'''. Ensure the web server starts up with the system every time.
# In a browser on your local computer, copy and paste the address for your Linux VM. It doesn't load, does it? We're not done. Move to '''Part 2''' to deal with the firewall.

== Part 2: Allowing Web Traffic ==
In this section, you will follow security best practices to allow web server traffic into your VM. We'll open a firewall exception to allow requests to our web server through, so we can access our new web server from the Internet.

# Before making changes, it's a good idea to review our current rules: <code>iptables -L -vn --line-numbers</code>
# Add your rule exception. Web traffic is typically served on TCP port 80, and that's what we'll use: <code>iptables -A INPUT -p tcp --dport 80 -j ACCEPT</code>
# Go back to your local browser, and reload the page. Does it work now?
# If it does, congratulations! You're almost done.
# Back in you SSH session, '''save your new rules'''! Remember, changes you make will be erased when you shut down unless you save them.

== Part 3: Editing Your Apache Website ==
Finally, modify the main page. Currently, it's displaying the default Apache splash page. Let's change that.

# Navigate to: '''/var/www/html'''
# List all files in this directory. There are none; this is expected.
# Open a new vim session for '''index.html''' in this location.
# Using HTML, give it a title of: '''OPS705 Linux Server - Winter 2022'''.
# Using HTML, add to the body: '''Name: yourname'''
# Using HTML, add to the body as a new line: '''Student Number: yourstudentnumber'''
# Save and quit the vim session.
# In your local browser, refresh the page. If your changes show up, you're done!

= INVESTIGATION 2: Setting Up A Web Server on Windows Server 2019=
Setting up an Internet Information Services web server on an Azure VM is incredibly easy, especially in contrast to the Apache setup.

== Part 1: Updating and Securing Windows Server 2019 ==
# Spin up your Windows Server VM, and wait until it's fully started up.
# In the Azure blade for your Windows Server VM, click on the '''Manage artifacts''' item in the menu bar to the left.
# In this new window, click on the '''Apply artifacts''' button. This will bring you to the ''Add artifacts'' screen.
# In the ''Add artifacts'' search field, type '''Time''.
# Click on '''Set Time Zone''' in the results listing, then click '''Add''' in the next window.
# You'll be returned to the ''Add artifacts'' window.
# Add the following additional artifacts:
## Firefox
## Windows Firewall operations – Enable ICMP (Ping)
## Installs the latest Windows Updates
# You'll be returned to the ''Add artifacts'' window. Simply click '''OK''' to install them.
# The ''Manage Artifacts'' window will return, and a new entry for each artifact will appear. Their statuses will cycle through ''Pending'', ''Installing'', and finally ''Succeeded''.
# When all artifacts are in a ''Succeeded'' state, move to Part 2. (This may take 10-20 minutes.)

== Part 2: Installing and Verifying the IIS Web Server ==
# Spin up your Windows Server VM, and wait until it's fully started up.
# In the Azure blade for your Windows Server VM, add and apply the '''Internet Information Services (IIS)''' artifact.
# When complete, open a browser inside the Windows Server VM, and navigate to <code>http://localhost</code>. You should see the IIS default splash page. Congratulations!

== Part 3: Editing Your IIS Website ==
# First: In a new file explorer window, find the ''View'' menu item near the top, and click ''File name extensions''.
# Next: Open '''Server Manager''' from the Start menu and click on the '''Local Server''' menu bar option.
# Towards the top of the window, click '''Tools > Internet Information Services (IIS) Manager'''
# In the new window in the ''Connections'' menu column on the left, expand the '''Sites''' folder and click on '''Default Web Site'''.
# In the ''Actions'' menu column on the right, click '''Explore'''. This will open a new folder where your IIS web pages are stored.
# Right-click anywhere in that window, click '''New > Text Document'''. Name it '''index.html'''.
# Open the text file, and write the same HTML code as Investigation 1, changing the title tag to: ''OPS705 IIS Web Server - Winter 2022''.
# Refresh your browser page from ''Part 2''. You should see your new code.
# On your host computer, open a browser and navigate to the URL you used to remotely connect to your Windows Server VM. Unlike the Linux Server in Lab 3, the web page you created does not appear. We still have some work to do.

= INVESTIGATION 3: Routing Through Your Linux Server =
In this investigation, you'll set up your Linux Server VM to forward requests to your Windows VM's IIS web server. This is an advanced topic. Reviewing the Week 5 material is highly recommended. The following investigation assumes you understand the concepts discussed in those lectures.

== Part 1: Enabling System-Level Forwarding on Your Linux Server ==
# Remote SSH into your Linux Server VM.
# Elevate to root.
# Use vim to open '''/etc/sysctl.conf'''
# Add the line: <code>net.ipv4.ip_forward = 1</code> Make sure it's a new line, and that it '''doesn't''' start with a ''#'' symbol.
# Save and quit vim.
# At the command prompt, run: <code>sysctl -p</code>
# Confirm you've properly enabled system-level forwarding with the following command: <code>sysctl net.ipv4.ip_forward</code>
# The response from the command above should say '''net.ipv4.ip_forward = 1'''. If not, revisit the steps in Part 2.

== Part 2: Port Forwarding Using NAT ==
# Remote into your Windows Server VM, open Command Prompt, and run <code>ipconfig</code> Write down the 10.x.x.x IP address displayed.
# Remote SSH into your Linux Server VM, and elevate to root.
# Confirm you can access the IIS web server on your Linux VM by running: <code>curl '''IP-address-from-step-1'''</code> If you see plain HTML code displayed, move to the next step.
# We're going to be working with the NAT table. Let's look at the NAT rules listing with the following command: <code>iptables -t nat -nvL --line</code>
# Set up a port forwarding rule so all requests to sent your Linux VM on port 8080 get forwarded to your Windows VM on port 80. Run the following: <code>iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination ''windows-server-ip-from-step-1'':80</code>
# Set up NAT for all forwarded traffic: <code>iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE</code>
# Confirm your new NAT table rules with the command from Step 4.

== Part 3: Adding Forwarding Firewall Rule Exceptions ==
# Create a firewall rule to allow forwarded traffic destined for TCP port 80: <code>iptables -A FORWARD -p tcp --dport 80 -j ACCEPT</code>
# Create a firewall rule to allow forwarded traffic sent from TCP port 80: <code>iptables -A FORWARD -p tcp --sport 80 -j ACCEPT</code>
# Watch your firewall rules and their packet counters with the following command: <code>watch iptables -nvL --line</code>
# In a browser on your local computer, paste the URL for your Linux VM, adding ''':8080''' to the end of the address, then hit Enter.
# If you've done your work right, the Windows IIS web page should appear!
# Review the packet count from your watch command in Step 3. Notice the new forward rules are working! Keep this in mind for troubleshooting.
# In your SSH session, use the keyboard combination '''Ctrl''' and '''c''' to halt the watch program.
# Now that you know your new rules work, '''save your new rules'''!

= Lab Submission =
Submit to Blackboard full-desktop screenshots (PNG/JPG) of the following:

# Browser window showing the Linux Apache page (on your local computer, not displayed on your VM).
# Browser window showing the Windows IIS page (on your local computer, not displayed on your VM).
# SSH session window with your iptables rules listed.
# SSH session window with your iptables NAT table rules listed.

Your professor will review your page directly; the screenshots are a backup in case of catastrophic issues.

'''Your professor will not check your lab until the screenshot has been submitted.'''

Make sure to shut down your virtual machines when you're done!

[[Category:OPS705]]
[[Category:OPS705 Labs]]
[[Category:Digital Classroom]]
[[Category:Winter 2022]]
