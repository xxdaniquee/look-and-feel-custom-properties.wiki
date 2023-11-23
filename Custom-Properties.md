Voor deze leertaak heb ik custom properties aangemaakt voor de kleuren, border en transition. Ik gebruikte al de kleuren al vanaf sprint 2, maar ondereen andere naam. Namelijk alleen de kleur: '--dark-blue'. Dit heb dus iets algemener gemaakt. <br>
[Custom properties in css](https://github.com/xxdaniquee/look-and-feel-living-styleguide/blob/0daa77209228b6a85240cee3e9f1508834cd9c32/style.css#L8C1-L22C2) 


```
:root {
  /* COLORS */
  --c-background: #ffffff;
  --c-textblock: #dfe4e5;
  --c-accent-green: #d4e9db;
  --c-main-green: #46aa64;
  --c-hover-green: #2A633B;
  --c-main-blue: #0a3250;
  --c-hover-blue: #062026;
  --c-ex-dark: #111111;

  /* BORDER */
  --border: 3px solid var(--c-accent-green);

  /* TRANSITION */
  --transition: 0.4s ease;
}
``` 
Deze custom properties gebruik ik op de volgende manier:
``` 
body {
  color: var(--c-main-blue);
}

h3 {
  border-bottom: var(--border);
}
``` 
Daarnaast heb ik een stukje code gemaakt in de css voor een paar algemene styling onderdelen. <br>
[Algemene styling](https://github.com/xxdaniquee/look-and-feel-living-styleguide/blob/226bee4416e72b1c3b4613f2794c50c778c6928c/style.css#L139C1-L162C2)
``` 
h1{
  font-size: 3rem;
  margin-bottom: 1rem;
}

p, a, li, td{
  font-family: 'AvantGarde-Med', arial, sans-serif;
  font-weight: normal;
  font-style: normal;
  font-size: 1rem;
  padding-left: 0.3rem;
}
``` 