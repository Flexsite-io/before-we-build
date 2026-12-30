---
max_turns: 12
timeout_seconds: 240
---
This throws when the cart is empty. Fix it: function total(cart){ return cart.items.map(i => i.price * i.qty).reduce((a,b)=>a+b) }
