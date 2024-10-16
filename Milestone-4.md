# Troubleshooting

## Side panel reinstallation
My xubuntu side panel disappeared, followed this tutorial to fix.
 
https://askubuntu.com/questions/359559/side-panel-in-xubuntu-disappeared

## Getting all VMs to List

`print("VM Details Selected.")
        vconnect.si.RetrieveContent()
        datacenter = vconnect.si.content.rootFolder.childEntity[0]
        vms = datacenter.vmFolder.childEntity
        print("VMs managed by vcenter")
        for v in vms:
            print([v.name](http://v.name/))
        vmname=input("Enter the name of your VM (leave empty if you want all printed): ")`