## DrugDealing Plugin Wiki

> ### Description
This plugin will implement drug plants into the game, there are two different types of plants: coke plants and weed plants.
Drug plants need to be planted on Farmland blocks.  
Once grown they can be harvested by destroying them by hand or with water or by destroying the farmland by jumping on it, _It's suggested to not use strange methods to harvest plants (e.g. with pistons)_.  
When harvested correctly the grown plant will drop two plants.  
Plants can be brought to **producers** to convert them in the final product that can be sold to **dealers**. 
 
**Supported versions: 1.13.\*, 1.14.\***

**Dependencies: Vault 1.7 or higher, Citizens 2.0.25 or higher**

**Download page: Download page currently not available**

![Planted drugs](images/plants.png)

> ### Customization
* ### messages.yml
  _(ServerFolder/plugins/DrugDealing/messages.yml)_  
  Every in-game message is customizable from the **messages.yml** file.
  ###### Console log messages and the help menu are excluded
* ### configs.yml
  _(ServerFolder/plugins/DrugDealing/configs.yml)_  
  * Plants growth time  
  Minimum an maximum growth time are customizable from the **configs.yml** file.   
  * Drugs prices  
  Drugs prices are customizable from the **configs.yml** file.

> ### Commands
###### Commands are only executable by players
* ### /drugdealing or /dd  
 
  **Usage** _/drugdealing [page] [page number]_  
  **Description** _Opens ingame help menu_  

  **Pages**
  * **drugdealing** or **dd**
  * **setcriminal** or **setnpc**
  * **getplant**
  * **getdrug**
  * **permissions**  
  Lists every permission used by the plugin

* ### /setcriminal or /setnpc
  **Usage** _/setcriminal \<criminal role> \<name>_  
  **Description** _Spawns a criminal NPC_  

  **Criminal Roles**
  * **Producer**  
  Plants can be brought to producers to convert them in the final product drug rightclicking them with plants in the main hand  
  * **Dealer**   
  Drugs can be brought to dealers to sell them rightclicking them with drugs in the main hand  

* ### /getplant
  **Usage** _/getplant <plant type>_  
  **Description** _Gives a drug plant to the player_  

  **Plant types**  
  * **weed**  
  * **coke**  
* ### /getdrug  
  **Usage** _/getplant <drug type>_  
  **Description** _Gives a drug to the player_  

  **Drug Types**  
   * **weed**  
   * **coke**  
    If consumed will give _Speed 3_

> ### Permissions
  ##  TODO  