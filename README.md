# Lifecycle Program: KO WEAR

**Case study · E-commerce lifecycle marketing · Klaviyo, SMS, GA4, Hotjar**

At KO WEAR, I built and run the lifecycle email and SMS program for about **17,000 subscribers**. Every stage of the customer journey has its own automated flow, and every message is tracked back to orders in GA4.

## Results

- 💰 **$297K** in online sales in the store's first year
- 📈 Conversion rate from **0.68% to 1.18%**
- 📦 Orders grew **18x**
- 🚚 Shipping errors down **30%+**, with fulfillment time down to **one day**

## The lifecycle flows

| Stage | Flow | What the customer gets |
| --- | --- | --- |
| Welcome / onboarding | [Welcome series](flows/welcome-series/) (4 emails) | 10% off, best sellers and reviews, a jean fit guide, and an "offer ending" reminder |
| Abandoned cart | [Abandoned cart](flows/01-abandoned-cart.html) (3 emails) | A reminder with the product, answers about fit and shipping, then a small offer |
| Post-purchase | [Thank you + complete the look](flows/05-post-purchase.html) | Matching products based on what they bought (for example, a hat → t-shirts that go with it) |
| Personal moment | [Birthday](flows/02-birthday.html) | A birthday discount, triggered by each customer's own date |
| Milestone | [Anniversary](flows/03-anniversary.html) | A gift at the one-year mark |
| Loyalty | Loyalty points | Points on every order, with reminders to use them |
| Win-back | [We miss you](flows/04-win-back.html) | A reminder and a coupon for customers who haven't bought in a while |
| All stages | [SMS messages](flows/sms.md) | Short, timely follow-ups by text |

An on-site pop-up (Privy) captured new subscribers with the 10% welcome offer and started the welcome series.

### Onboarding journey: the welcome series

Each email answers one reason a new subscriber might not buy yet. Subscribers exit the series as soon as they place an order.

| Email | Goal | Why |
| --- | --- | --- |
| 1. [Welcome offer](flows/welcome-series/1-welcome-offer.html) | First order with 10% off | Give a clear, simple reason to buy now |
| 2. [Best sellers + reviews](flows/welcome-series/2-best-sellers-reviews.html) | Build trust | Show what other customers love |
| 3. [Jean fit guide](flows/welcome-series/3-jean-fit-guide.html) | Remove sizing doubt | Customer interviews showed sizing was a top reason people didn't buy |
| 4. [Offer ending](flows/welcome-series/4-offer-ending.html) | Use the discount | A gentle sense of urgency |

## How I build an onboarding journey

This is the approach behind the KO WEAR welcome series, and it works the same way for any product where the goal is a first key action: a first order, a registration, or a first use of a service.

1. **Start with the one action that matters.** At KO WEAR, it's the first order. For a membership or health benefit, it would be registering and using the service once.
2. **Trigger it at the right moment.** The journey starts the moment someone signs up, while their interest is highest.
3. **One message, one goal.** Each email removes one reason the person hasn't acted yet, with one clear call to action.
4. **Space it out.** A rough rhythm: day 1 welcome and the first step, around day 3 the most useful benefit or proof, around day 7 a clear push to act.
5. **Branch by behavior.** Someone who doesn't open gets a different subject line or a text message. Someone who clicks but doesn't act gets help with what's stopping them.
6. **Exit as soon as they act.** No one gets a reminder for something they already did.
7. **Measure the action, not the opens.** Success is the share of people who take the key action, compared with a small control group that gets no messages.
8. **Test and improve.** Start with the step where the most people drop off.

| Step | KO WEAR (first order) | A health benefit (first use) |
| --- | --- | --- |
| Day 1 | Welcome + 10% off | Welcome + one simple first step, like saving the nurse line |
| Around day 3 | Best sellers and reviews, then a jean fit guide | The most useful benefit, like finding an in-network doctor |
| Around day 7 | "Your offer is ending" | A clear invitation to use the service once |
| No open | New subject line | Follow-up by SMS or push |
| Goal | First order | Registration and first use |

## Offer decisioning: who gets which offer

Not every customer needs a discount. I set simple rules by segment to decide what each person gets next:

| Customer | What they get | Why |
| --- | --- | --- |
| Subscribed, never bought | A first-order discount | Give a reason to make the first purchase |
| Started checkout and left | The abandoned cart flow (offer only in the last email) | Answer their question first, discount last |
| Keeps viewing the same product | A campaign for that product | Show what they already want |
| Loyal, buys often | New products and loyalty points, no discount | They already buy, so there's no need to give away margin |
| Hasn't bought in a while | Win-back coupon | Bring them back |
| Just returned an item or got many emails | Nothing for a while | Avoid fatigue and unsubscribes |

It's the same idea as Next Best Action in large CRM programs, applied at a smaller scale.

## Built to scale: standardization with reusable content blocks

To standardize email production, every email is built from the same set of **universal content blocks**: header, benefits bar, coupon box, CTA button, and footer. Each block is designed once and reused everywhere. New emails launch faster, the brand stays consistent, and a change like a new shipping policy is made in one place and shows up in every email.

👉 [See the content blocks](content-blocks/)

## How I fixed the conversion rate

When the online store launched, conversion was low, about **0.68%**.

1. **Found where people left:** GA4 funnel data showed the drop-off points. Hotjar heatmaps showed what people were doing on the product pages: many kept clicking the size chart, a sign they weren't sure about their size.
2. **Asked why:** we interviewed customers, with a $50 gift card as a thank-you.
3. **Learned two things:** shipping time mattered a lot, and many people weren't sure about their jeans size.
4. **Acted on it:**
   - made shipping faster, through a training program for the store and operations teams (see below)
   - highlighted fast shipping on the website and in every email
   - offered free exchanges, so size was no longer a risk
   - rewrote the product pages

Conversion went to **1.18%**, and the store reached **$297K** in its first year.

## Shipping training program

Fast shipping was a promise in every email, so the operations behind it had to deliver.

- **Found the problems:** I analyzed order and shipping error data for each store, along with customer reviews, to find the most common mistakes during packing and shipping.
- **Built the training:** I prepared presentations on those mistakes and how to avoid them.
- **Ran it every month:** I led a monthly online training program for the store and operations teams.

**Result:** shipping errors dropped by **more than 30%**, and fulfillment time went down to **one day**.

## Measurement

- **UTM tags on every link**, so each email and SMS ties back to orders and revenue in GA4
- **Channel metrics:** open rate, click rate, unsubscribes
- **Real outcome:** orders and revenue per message
- **Quarterly reports** to ownership with findings and recommendations

## Ongoing project: making product colors easy to understand

🚧 **In progress**

**The problem:** product data imported from brands like Oakley came with supplier color codes instead of color names. For example, an Oakley hat showed **"100"** for black and **"A"** for red. Customers couldn't tell what color they were choosing.

**How I found it:** Hotjar heatmaps showed customers clicking back and forth between color options without adding to cart. Customer interviews explained why: they couldn't tell which color was which. It was a small detail that was quietly stopping people from buying.

**What we're doing:** I turned the feedback into requirements and I'm working with our developers to:

- show each color as a **color swatch**, so customers can see it at a glance
- show a **clear color name** next to it, like "Red" or "Black"
- map supplier codes to readable names, so every new product shows the right color from the start

| Supplier code | What the customer saw | What they'll see |
| --- | --- | --- |
| 100 | "100" | ⚫ Black |
| A | "A" | 🔴 Red |

**How we'll measure it:** fewer customer questions about colors, fewer color-related returns and exchanges, and a higher conversion rate on the affected products.

## A test that didn't work

We tested **"buy two, get 30% off the second item"**, expecting a bigger discount to drive larger orders. It never beat a simple **10% off one item**.

**Lesson:** a clear, easy offer beats a bigger but more complicated one. The customer had to commit to two products before seeing any benefit. We went back to a simple 10% off, and for big moments like Black Friday we used a straight 30% off.

## Creator partnerships

I built a **Meta Partnership Ads** program with 10 creators. The best-performing creator drove **500 sales of a single product**.

## About these files

The flows in this repo are **recreated examples** that show the structure, logic, and copy style of the program. They use **Klaviyo template tags**, which work much like Liquid (the language used by Braze and Shopify). Discount codes and links are placeholders.

## Team

I lead a developer and two designers and work with an outside agency. For each launch, I write the brief, set the timeline, and review the work with design so the message and the visuals tell the same story.
