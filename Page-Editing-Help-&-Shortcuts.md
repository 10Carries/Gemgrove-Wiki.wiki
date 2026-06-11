When you edit a page, check the Preview to make sure nothing broke before you save. Leave an edit message about what you changed for better organization.
<a name="link"></a>
## Link to a specific section on this page:<br>
do `[Visible text](#assigned-name)` where the fast link is
<br>
do `<a name="assigned-name"></a>` where you want the link to go
replace Visible text with what you want the link they press to say. replace assigned-name with a unique name that makes sense based on where the link goes, the assigned name in both parts has to be the same to link it up.
[Visible text](#assigned-name)


## Center alligned image:<br>
`<p align="center">`
<br>
  `<img src="insert link here" alt="Server Spawn" width="600">`
<br>
`</p>`<br>
Replace insert link here with a link to an image. If the image is a custom image(like server screenshot) not available online, message .timthetom on discord and ask him to add the image to the github repository so it can be used on any page. Change width=600 to a different number to change the scale of the image to make it fit in better.
<p align="center">
  <img src="https://github.com/10Carries/Gemgrove-Wiki/blob/main/gemgrove_spawn.png" alt="Server Spawn" width="600">
</p>

<a name="assigned-name"></a>


## Dropdown information <br>
`<details open>`<br>
  `<summary><h3>Drop down title here</h3></summary>`

`Drop down text here`

`</details>`

<details open>
  <summary><h3>Drop down title here</h3></summary>

Drop down text here

</details>

the word open in `<details open>` makes the dropdown open by default. To make it be closed and make viewer have to open it, remove the word open.


## Link to another page

`[[page name]]`

If the page exists, the link will be blue. Otherwise, it will be red. If you have a github account and click a red link, it will ask you to create the page. Make sure the name is accurate otherwise it won't link up.

To have link name be different than the page name do:

`[[display text|page name]]`

To link to the specific part of another page:<br>
`[[display text|Page Title#assigned-name]]`<br>
Assigned name is the same as [here](#link)

[[page name]]<br>
[[display text|page name]]<br>
[[display text|Page Title#assigned-name]]
