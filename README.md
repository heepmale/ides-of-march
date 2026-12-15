# The Ides of March

<p align="center">
  <img src="print/cards/en/role-caesar.jpg" width="150" alt="Role card: Caesar">
  <img src="print/cards/en/omen-04.jpg" width="150" alt="Omen card 4: A Raven from the Right">
  <img src="print/cards/en/effect-veni-vidi-vici.jpg" width="150" alt="Effect card: Veni, Vidi, Vici">
  <img src="print/cards/en/legionary-front.jpg" width="150" alt="Legionary card">
</p>

All games lie on a spectrum of how much the players' strategies can influence their probability of winning.
Most casual games lie somewhere in the middle: thinking of a solid strategy does help, but there is also luck involved.
On one extreme there are games like chess and Go, which are pure skill.
My objective with this project was to create a game on the exact opposite extreme:
**No matter the strategies of all players, everyone's probability of winning stays the same.**
We may call this property strategy independence.
Under this constraint, I wanted it to be as fun and engaging as possible.
Not some degenerate mathematical construction: the players should have the illusion of control.
This way, it can be used as a prank.
You explain the rules of the game like any casual game, but never mention that it's strategy independent.
The energy you save by not having to think of winning strategies, you can put into a fun group dynamic and keeping the secret.
Discuss strategies with the other players, try to convince them to help you, enact bizarre strategies that confuse the other players; there are no limits to your creativity.
This way it is a great experience for everyone.
And if at some point the others have figured out the strategy independence, or you have told them, you could use it as a game for gambling.
My attempt at these objectives is "The Ides of March".


## How it works

Every player secretly belongs to a faction (Caesar's loyalists, the conspirators or the heir) and commands an army of legionaries. Players attack each other and join battles on either side. In a battle, every committed legionary draws an omen card; whoever draws the highest omen wins the battle for their side and takes all legionaries of the losing side. At the end, a civil war decides the winner the same way.

The trick: at every moment, a faction's chance to win is exactly its current share of all legionaries. Battles shift these shares, but no strategy, alliance or betrayal can shift them in your favor, because every single battle is fair in expectation. If I commit m of the n legionaries in a battle and the other side commits g:

```
my omen is the highest:   probability m/n  →  I gain g
my side loses:            probability g/n  →  I lose m
otherwise (an ally wins)                   →  ±0

expected gain:  (m/n)·g − (g/n)·m = 0
```

The full rules: [Rulebook (PDF)](print/rules-en.pdf)

## What's in here

```
print/
  cards/de, cards/en       all cards as JPG, 815 × 1110 px (63 × 88 mm with bleed, 300 dpi)
  rules-de.pdf, rules-en.pdf     rulebook, 8 pages A5
  secret-de.pdf, secret-en.pdf   the sealed letter for the host (spoilers)
source/
  cards/, rules/, secret/  the designs as HTML (made with Claude Design), de/ and en/
  style/                   colors and fonts
```

## Printed cards

<p align="center">
  <img src="photos/printed-cards-de.jpg" width="380" alt="The printed German cards: legionaries, roles, omens and effects">
  <img src="photos/game-position.jpg" width="380" alt="An example position during a game">
</p>

The German version of the cards, printed. The second picture shows an example position during a game: Brutus is already dead, and a battle is underway, just after the omens were drawn.

## Playing without printing

You don't need the printed cards: standard playing cards work just as well for the roles, effects and omens, and coins or other cards for the legionaries.

## Feedback

Have fun with it! I'm happy about any feedback, stories from your game nights and ideas for improvements, just open an issue here on GitHub.

## Made with AI

For transparency: I created this game with the use of generative AI.

## License

The Ides of March © 2026 Lennart Heepmann, licensed under CC BY-NC 4.0
https://creativecommons.org/licenses/by-nc/4.0/
