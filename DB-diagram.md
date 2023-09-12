

![job](https://github.com/lauren-lancaster/job/assets/128330634/32570fef-9861-4137-b6f4-58ce3a1ee150)



### Document /n

**[Collection] Users** /n
> id: integer /n
> name: string /n
> role: string /n
> **[Sub-Collection] User_Skillset**
> > skill: array
> **[Sub-Collection} Jobs**
> > id: integer
> > title: string
> > company: string
> > description: string
> > contract: string
> > salary: integer
> > user_notes: string
> > liked: boolean
> > status: string
> > **[Sub-Collection] Job_Skillset**
> > > skill: array
> > **[Sub-Collection] Job_Contact**
> > > job_listing: string
> > > hiring_manager: string
> > > email: string
> > > apply: string 