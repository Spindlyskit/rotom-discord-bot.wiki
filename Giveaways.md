Giveaways are a feature that allows users to giveaway pokémon! A giveaway can be created by anyone (only % and above can create for other members). A giveaway shows everyone the pokémon that is up for grabs and gives join instructions. The giver's friend code is DMed to the winner once they've won.

## Giveaway types
### Lottery 
A lottery giveaway is a type of giveaway that can be joined by anyone. After two minutes the winner is picked out of those who joined the giveaway. The choice is random.

### Question
A question giveaway is a type of giveaway that has a question assigned to it. The winner is the first user who can answer the question correctly! *Question giveaways can not be entered by the creator.*

Giveaways are created and managed using the series of subcommands beneath this paragraph. In order to use one of these commands use `[p]giveaway \<subcommand> [subcommand args]`

## Subcommands
| Name | Syntax | Description | Required Rank |
| ---- | ------ | ----------- | ------------- |
| question | question \<giver> \<ot> \<tid> \<fc> \<prize> \<question> \<answer> | Create a question giveaway in the current channel using the provided information. | Anyone can create but only % and above can create for other users. |
| lottery | lottery \<giver> \<ot> \<tid> \<fc> \<prize> | Create a lottery giveaway in the current channel using the provided information. | Anyone can create but only % and above can create for other users. |
| viewanswer | viewanswer | View the answer to a question giveaway (DMed to the author) | Giver, Creator or & and above |
| end | end | End the current giveaway in the guild this command is run in | Creator or & and above | 
| join | join | Join the current lottery giveaway | N/A |
| guess | guess \<answer> | Attempt to answer the current question giveaway | N/A |
| remind | remind | DM the giveaway information to the author | N/A |
| leave | leave | Leave the current lottery giveaway | N/A |

#### todo
 \- **Add support for whole sets as prize instead of just a pokémon!**  
 \- Add `changequestion` and `changeanswer` sub commands.  
 \- Allow disabling of giveaways per-channel.  