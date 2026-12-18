---
name: order-boards
description: Price and order a board from JLCPCB or PCBWay, and replace a part the factory is out of. Use when the person asks what a board costs, wants to order it, or a quote comes back without a price.
---

# Order boards

1. The board needs a passing `check_board` of its saved state. If it has none, use the `check-and-fix-a-board` skill first.
2. Call `quote_order` with how many boards the person wants. A quote whose `status` is `pending` is still pricing: call `quote_order` again with the same boards.
3. Show each factory's price side by side and let the person pick. Never pick for them.
4. A quote with no price says why in `problem`. When it lists `unfulfilled_parts` with the reason `stock`, the factory does not have enough of those parts, and asking again will not change that:
   - Tell the person which parts are short, by reference and part number, and ask whether Rocky should replace them.
   - If they agree, call `ask_rocky` on the project and ask it to replace those references with parts that factory stocks, naming the factory and how many boards. When the result has `choices`, Rocky is asking: the person decides.
   - Follow the turn with `wait`, then use the `check-and-fix-a-board` skill again. Call `quote_order` again only after the latest check has finished and passes.
   - Only the new quote confirms the factory has enough of the replacement. If it is short again, say so and repeat with the person's agreement.
5. Before `place_order`, confirm three things with the person: the quote, the delivery address, and siliXon's end-use declaration as the tool states it. When the result has `needs`, ask the person and call `place_order` again with the same quote and their answer.
6. Give the person the `order_url`: they pay the factory there. `list_orders` and `read_order` follow the order through production and shipping.
