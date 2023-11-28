_## Welcome to the ansible wiki!!!_

## What is the Ansible when to use?

```Ansible is an open-source automation tool, used for IT tasks such as [configuration management](https://www.simplilearn.com/configuration-management-2-article), application deployment, intraservice orchestration, and provisioning
Benefits of Ansible
•	Free: Ansible is an open-source tool.
•	Very simple to set up and use: No special [coding](https://www.simplilearn.com/tutorials/programming-tutorial/coding-for-beginners) skills are necessary to use Ansible’s playbooks (more on playbooks later).
•	Powerful: Ansible lets you model even highly complex IT workflows. 
•	Flexible: You can orchestrate the entire application environment no matter where it’s deployed. You can also customize it based on your needs.
•	Agentless: You don’t need to install any other software or firewall ports on the client systems you want to automate. You also don’t have to set up a separate management structure.
•	Efficient: Because you don’t need to install any extra software, there’s more room for application resources on your server.
What is the default mechanism of ansible?
Ansible communicates with remote machines over the SSH protocol. By default, Ansible uses native OpenSSH and connects to remote machines using your current user name, just as SSH does```

##why ansible is agentless?

Ansible is considered agentless because it doesn't require the installation of any software or agents on the remote hosts (servers) that it manages. Instead of relying on agents, Ansible uses SSH (Secure Shell) to establish a connection with the remote hosts and execute commands
1.Simplicity: Since Ansible doesn't need any agents installed on the remote hosts, the setup and configuration are simpler compared to agent-based systems.
2.Ease of Management: There is no need to worry about maintaining and updating agents on each managed host. This reduces the administrative overhead associated with agent-based solutions.
3.Reduced Security Risks: Ansible's agentless architecture minimizes security risks because it doesn't introduce additional software that could be vulnerable to security threats. It relies on existing secure communication protocols like SSH.
4.Compatibility: Ansible can manage a diverse range of systems and platforms, regardless of the underlying operating system, as long as they support SSH. This makes Ansible versatile and widely applicable in heterogeneous 

what are all the various modules used in ansible?
Ansible is a powerful open-source automation tool used for configuration management, application deployment, and task automation.
Ansible organizes tasks into playbooks, and these playbooks can include various modules to carry out specific functions
Ex of Ansible modules:
Command Modules:
File Modules:
Package Modules
Service Modules
User Modules:
System Modules:
Filesystem Modules:
Database Modules:
Security Modules:
Cloud Modules:
Networking Modules:
if we are not able to find any modules in ansible what to do?
If you're unable to find a specific module in Ansible, there are a few steps you can take to troubleshoot and resolve the issue:
1.	Check Ansible Documentation: The official Ansible documentation is a comprehensive resource. Make sure to consult the documentation for the version of Ansible you are using. The documentation provides a list of all modules along with usage examples.
2.	Update Ansible: Ensure that you are using the latest version of Ansible. New modules are frequently added, and updates may include bug fixes or improvements.
3.	Search on Ansible Galaxy: Ansible Galaxy is a community hub for sharing Ansible roles. If you can't find a module in the core set, someone may have developed a role that includes the module you need.
4.	Community Support: If you still can't find the module or need assistance, consider reaching out to the Ansible community.
Which version of ansible used?
2.8 and 2.9


What is a fact ?
fact is the property of the node mentioned in the inventory file. 
By default, ansible is going to gather all the facts of the machines mentioned in the inventory file.
How can you control the collection of facts in ansible?
Ansible, you can control the collection of facts through the use of the "gather_facts" task. Ansible automatically gathers facts about remote hosts before executing tasks, and you can customize this process based on needs. 
Below  are some ways to control the collection of facts in Ansible:
1.	Disable Fact Gathering:
gather_facts parameter to no

- hosts: target_hosts 
    gather_facts: no 
    tasks: 
2.	Customize Fact Gathering:
3.	Conditional Fact Gathering:
- hosts: your_target_hosts 
gather_facts: yes 
when: your_condition 
tasks: # Your tasks go here
What is the difference between copy and template Module in ansible?
Both the copy and template modules are used for managing files but they serve different purposes.
•	The copy module is used to copy files from the local machine to remote machines. It simply takes a file from your machine and transfers it to the target machines without any modification.
•	The `template` module is the best option for advanced formatting or if the content contains a variable.
if you just need to copy a file without modification, use the copy module. If you want to dynamically generate content in the file using templates, use the template module.

### How to write a plybook to create a file and update the content on it?

- name: Create File and Update Content 
hosts: your_target_servers 
become: true # Run tasks with elevated privileges 
tasks: - name: Create a file 
ansible.builtin.file: 
path: /path/to/your/file.txt 
state: touch
- name: Update content of the file 
ansible.builtin.blockinfile: 
path: /path/to/your/file.txt 
block: | # Add or update content here This is the new content of the file.

### In a file want to block of lines to be inserted into the existing file using ansible or how to insert block of lines in existing file?

If you want to insert a block of lines into an existing file using Ansible, we can use the `lineinfile` module.
- name: Insert block of lines into a file
  hosts: your_target_host
  tasks:
    - name: Insert block of lines
      lineinfile:
        path: /path/to/your/file.txt  # Specify the path to your existing file
        insertafter: 'insert_after_this_line'  # Specify the line after which you want to insert the block
        block: |
          # Your block of lines goes here
          line1
          line2
          line3