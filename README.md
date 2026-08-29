```python
class Developer:
    def __init__(self):
        self.name = "Leung Hoi Yu Adrian"
        self.online_alias = "Phanlum"
        self.role = "Highschooler"
        self.loc = "Hong Kong SAR, China"
        
    def current_focus(self) -> dict:
        return {
            "learning": ["Java", "Databases"],
            "building": ["Minecraft Mods","AI Health Application","Mini Bus Terminal"]
        }

    def tech_stack(self) -> list:
        return ["Python", "Javascript", "SQL"]

    def contact(self) -> dict:
        return {
            "website": "://phanlum.pages.dev"
        }

if __name__ == "__main__":
    me = Developer()
    print(f"Hello World!, I'm {me.name}!")
```
