Had some issue with install, suspecting it was the slow internet speeds and nothing internal

Deliverables: on Drive

The documentation I used to get specifics about each vms is used by vcenter.name.local/mob and then get the vms that will get returned. 

Vital Commands:

To get a pyvmomi object with SSL

    from pyVim.connect import SmartConnect
    import ssl
    
    s = ssl.SSLContext(ssl.PROTOCOL_TLSv1_2)
    s.verify_mode = ssl.CERT_NONE
    si = SmartConnect(host=<hostname>, user=<username>, pwd=<password> 


To get an itterable VM list:

    si.content.viewManager.createContainerView(si.content.rootFolder [vim.VirtualMachine], True).view

Reflection:

Essentially, I needed to simply find vcenter.name.local/mob and that is where most of the time was spent.

Video:
[Here's the link](https://github.com/samvaudo/SYS_350-TechJournal/blob/main/Milestone%204/milestone-4-video_rV3JCK5v.mp4)