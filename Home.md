## DrugDealing Plugin Wiki

> ### Description
This plugin will implement drug plants into the game, there are two different types of plants: coke plants and weed plants.
Drug plants need to be planted on Farmland blocks.  
Once grown they can be harvested by destroying them by hand or with water or by destroying the farmland by jumping on it, _It's suggested to not use strange methods to harvest plants (e.g. with pistons)_.  
When harvested correctly the grown plant will drop two plants.  
Plants can be brought to **producers** to convert them in the final product that can be sold to **dealers**. 
 
**Supported versions: 1.13.\*, 1.14.\*, 1.15.\***

**Dependencies: Vault 1.7 or higher, Citizens 2.0.25 or higher**

### **[Download page](https://www.spigotmc.org/resources/drugdealing.82163/)**

***

![Plantation](https://github.com/TommyT0mmY/DrugDealing-plugin/blob/master/images/plantation.png?raw=true)

***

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
 
  **Usage** _/drugdealing \<topic> [page number]_  
  **Description** _Opens ingame help menu_  

  **Pages**
  * **drugdealing** or **dd**
  * **setcriminal** or **setnpc**
  * **removecriminal** or **removenpc**
  * **getplant**
  * **getdrug**
  * **permissions**  
  Lists every permission used by the plugin

* ### /setcriminal or /setnpc
  **Usage** _/setcriminal \<criminal role> \<name> [not accepted drug types...]_  
  **Description** _Spawns a criminal NPC_  

  **Drug types**
  * **COKE_PLANT**
  * **COKE_PRODUCT**
  * **WEED_PLANT**
  * **WEED_PRODUCT**

  **Criminal Roles**
  * **Producer**  
  Plants can be brought to producers to convert them in the final product drug rightclicking them with plants in the main hand  
  * **Dealer**   
  Drugs can be brought to dealers to sell them rightclicking them with drugs in the main hand  

* ### /removecriminal or /removenpc
  **Usage** _/removecriminal_  
  **Description** _Right clicking an NPC after that command is going to delete it_  

* ### /getplant
  **Usage** _/getplant \<plant type>_  
  **Description** _Gives a drug plant to the player_  

  **Plant types**  
  * **weed**  
  * **coke**  
* ### /getdrug  
  **Usage** _/getplant \<drug type>_  
  **Description** _Gives a drug to the player_  

  **Drug Types**  
   * **weed**  
   Cannot be consumed
   * **coke**  
    If consumed will give _Speed 1_  
    Shift + Right click to consume  

> ### Permissions


* **drugdealing.plant.coke**  
Permission to plant coke plant  
* **drugdealing.plant.weed**   
Permission to plant weed plant  
* **drugdealing.harvest.coke**  
Permission to harvest coke plant  
* **drugdealing.harvest.weed**  
Permission to harvest weed plant   
* **drugdealing.getplant.coke**  
Permission to execute /getplant coke  
* **drugdealing.getplant.weed**  
Permission to execute /getplant weed  
* **drugdealing.getdrug.coke**  
Permission to execute /getdrug coke  
* **drugdealing.getdrug.weed**  
Permission to execute /getdrug weed  
* **drugdealing.help**  
Permission to execute /drugdealing  
* **drugdealing.setnpc.dealer**  
Permission to spawn a Dealer NPC  
* **drugdealing.setnpc.producer**  
Permission to spawn a Producer NPC  
* **drugdealing.removenpc.dealer**  
Permission to remove a Dealer NPC  
* **drugdealing.removenpc.producer**  
Permission to remoev a Producer NPC  
* **drugdealing.usenpc.dealer**  
Permission to use a Dealer NPC
* **drugdealing.usenpc.producer**  
Permission to use a Producer NPC  
* **drugdealing.consume.coke**  
Permission to cosume coke drug  