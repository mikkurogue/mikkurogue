[![GitPulse Verified](https://www.gitpulse.dev/api/maker-summary/mikkurogue/badge?size=compact&theme=dark)](https://www.gitpulse.dev/profile/mikkurogue)

```rust
pub struct Mikku {
    pub name: &str,
    pub location: &str,
    pub languages: Vec<&str>,
    pub editor: &str,
    pub os: &str,
    pub periphs: (&str, &str),
    pub layouts: (&str, &str)
}

impl Default for Mikku {
    fn default() -> Self {
         Mikku {
            name: "Mikku",
            location: "Vantaa, Finland",
            languages: vec!["rs", "ts", "go"],
            editor: "Neovim",
            os: "Arch Linux",
            periphs: ("Dilemma v3 with ambient twilight", "MX Master 4s"),
            layouts: ("QWERTY", "colemak dh"])
       }
    }
}

```

Full stack programmer.
Finnish/Dutch

Mythic raider in WoW, I like games and anime alongside my programming.

Currently working on `srcvault`, a git forge alternative.



`Rust makes it hard to write bad code by making it hard to write code in general.`

