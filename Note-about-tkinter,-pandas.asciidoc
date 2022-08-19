**1. pandas support for csv file, loop data by row, column, convert to dictionary, ...**

**2. Note : we usually "global" key for a variable when you want to change a global variable or the global variable of the instance of element 👍 **


`def next_card():`
    `global current_card, flip_timer`
    `current_card = random.choice(data)`
    `flip_timer = window.after(3000, func=flip_card)`

flip_timer = window.after(3000, func=flip_card)


**3. using timer for trigger a event 👍 **

`def flip_card():`
    `canvas.itemconfig(card_title, text="English", fill="white")`
    `canvas.itemconfig(card_word, text=current_card['English'], fill="white")`
    `canvas.itemconfig(card_backgroud, image=card_back_img)`

`window = Tk()`
`window.title("Flashy")`
`window.config(padx=50, pady=50, bg=BACKGROUND_COLOR)`
`flip_timer = window.after(3000, func=flip_card)`