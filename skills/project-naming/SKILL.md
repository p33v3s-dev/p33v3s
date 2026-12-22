# Project and Product Naming

## Track the criteria

- Keep a running list of every naming criterion the user states, including the ones added in short corrections across turns. Apply the whole list to each new round instead of only the latest message.

- Treat a discarded direction as closed. Do not recycle a rejected pattern, suffix, language or reference brand in a later round unless the user reopens it.

- Generate at least three times as many candidates as you plan to show. Short invented names collide often, and the checks below will kill most of them.

## Check collisions before presenting

- Check every candidate before you present it as viable. A name the user falls for and then has to drop costs more than a slower round.

- Search the exact name with `browser.search`, alone and with the category words, such as the name plus software, operating system, app or the relevant industry. Open the strongest results with `browser.open` to confirm what the existing use actually is.

- Search near spellings and soundalikes too. A name that differs by one letter from an existing product in the same category is a collision in practice, and a name built to echo a famous competitor carries trademark risk even when the spelling differs.

- Check trademark registers for the finalists, in the user's country and in the main markets for the category. Read the owner, the goods or services and the status of each close result, since a live mark in a related class matters and a dead mark in an unrelated class may not.

- Check the practical namespaces the project will need, such as a domain, a GitHub organization or user name, package registries and app stores. Report each one as checked or unchecked, never as assumed free.

- Check meaning and pronunciation in the languages the name draws from and the languages of the intended audience. Flag awkward meanings, hard spellings and names people will mishear.

- When the user proposes a name, run the same checks before endorsing it. Enthusiasm first and research second is how a risky name gets adopted.

## Present the round

- Present only checked names as options. If a round is still unchecked, say so plainly and label the names as raw ideas, not recommendations.

- Give each presented name its meaning or origin, how it sounds, and the collision verdict with the evidence behind it. Link the sources that decided the verdict.

- Say what the check does not prove. A clear search is not legal clearance, and a formal trademark opinion is a lawyer's job when the name will carry a business.

- When a check kills a name the user liked, say so directly and bring a checked replacement in the same round. Do not defend the dead name or leave the user to restart from zero.

- End the round by restating the criteria in force and asking which direction to push. When the user is still deciding, keep the criteria and stop instead of pressing for a final choice.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for checking whether a name is taken by an existing repository or user.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [WIPO Global Brand Database](https://branddb.wipo.int) for trademark records across many national registers. Carry the finalist names into `browser.browse` and verify owner, classes and status for each close result.

- [INPI trademark search](https://busca.inpi.gov.br/pePI/) for Brazilian trademark records when the user or the project is based in Brazil. Carry the finalist names into `browser.browse` and search the exact name and its root in the relevant class.

## Alternatives for better results

- Coin names from roots in other languages when short real words keep colliding. Invented combinations clear registers more often and can still sound commercial.

- Test the finalists aloud and in writing with the user. A name that reads beautifully and stumbles when spoken will keep stumbling.

- Keep a written shortlist with verdicts across rounds, so a killed name and the reason it died stay visible and never get proposed again.
