

![job](https://github.com/lauren-lancaster/job/assets/128330634/7dc817b4-b247-49b5-9e37-c22dceaa4bb9)




### Document 

**[Collection] Users** 
> * id: integer 
> * name: string 
> * role: string
> * **[Sub-Collection] User_Skillset**
> > * skill: array
> * **[Sub-Collection] Jobs**
> > * id: integer
> > * title: string
> > * company: string
> > * description: string
> > * contract: string
> > * salary: integer
> > * user_notes: string
> > * liked: boolean
> > * status: string
> > * **[Sub-Collection] Job_Skillset**
> > > * skill: array
> > * **[Sub-Collection] Job_Contact**
> > > * job_listing: string
> > > * hiring_manager: string
> > > * email: string
> > > * apply: string 