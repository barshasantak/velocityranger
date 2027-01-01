## Velocity Ranger

<br>

## 1. Hero Section

**With Velocity Ranger you can: Predict with confidence. Plan with clarity.**

![velocity ranger](https://raw.githubusercontent.com/barshasantak/velocityranger/main/images/velocityranger-128.png)

<br>

How much can your team realistically deliver in the iterations ahead?

Velocity Ranger helps Agile teams make more informed planning decisions by transforming historical team velocity into a statistically grounded forecast of future performance.

Whether you're planning a release, estimating remaining work, or preparing for an upcoming milestone, Velocity Ranger gives you a clearer picture of what lies ahead.

**Stop relying on guesswork. Start planning with data.**

## 2. What Makes Velocity Ranger Different?

Traditional velocity-based planning often relies on historical averages. While useful, a single average doesn't tell the whole story, especially when team performance varies between iterations.

Velocity Ranger takes this a step further.

Using your team's historical iteration velocities and the number of iterations remaining, it calculates a **95% prediction interval for the average velocity across your planned iterations**.

Instead of presenting just one number, it provides a forecast range that helps you understand the potential variability in future team performance.

## 3. App features

![velocityranger-03](https://raw.githubusercontent.com/barshasantak/velocityranger/main/images/velocityranger-03.png)

<br>

| Feature | How it works |
|---|---|
| Live results | realtime calculations, no button click needed |
| Remembered inputs | Restored at the next launch |
| Copy results | **Copy Results** button or **⇧⌘C** |
| Help | Hover over the large range |
| Close | Closing the main window quits the app |

## 4. Simple Inputs. Meaningful Insights.

Getting started is straightforward:

- **Enter Historical Velocities:**
Provide at least five past iteration velocity values. Use your team's actual delivery history as the foundation for the forecast.

- **Specify Planned Iterations:**
Enter the number of iterations remaining in your planning horizon, from 1 to 99.

- **Get Your Forecast:**
Velocity Ranger calculates the expected average velocity and its 95% prediction interval, rounding the interval boundaries outwards to whole numbers for practical planning.

![velocityranger-01](https://raw.githubusercontent.com/barshasantak/velocityranger/main/images/velocityranger-01.png)

<br>

| Input | Rules |
|---|---|
| Past velocities | At least 5 numbers, each zero or more |
| Separators | Commas (preferred), spaces or a mix |
| Decimals | Use a full stop: `20.5`. `20,5` is read as two values |
| Planned iterations | Whole number from 1 to 99 |

<br>

![velocityranger-02](https://raw.githubusercontent.com/barshasantak/velocityranger/main/images/velocityranger-02.png)

<br>

## 5. Reading the results

- **Predicted average velocity per iteration:** where the average over the planned iterations is likely to fall.
- **Total:** the amount of work likely to be completed over all of them.
- **Single iterations vary more.** In the example, one iteration could reasonably land anywhere from about 9 to 37.
- **Forecasting one iteration** (`1`) gives the range for that iteration.

![velocityranger-04](https://raw.githubusercontent.com/barshasantak/velocityranger/main/images/velocityranger-04.png)

<br>

## 6. Built for Better Agile Planning

Velocity Ranger can help you:

- **Plan Releases:** Develop more realistic expectations of how much work your team can deliver.
- **Forecast Delivery:** Estimate future average velocity using historical performance.
- **Understand Uncertainty:** Look beyond a single average and consider a statistically derived prediction range.
- **Improve Commitments:** Bring greater quantitative discipline to sprint and release planning.
- **Make Data-Driven Decisions:** Use historical evidence rather than relying entirely on intuition.

## 7. Logs

Open **Console**, press **Start** to stream messages, and search for `TaraDesignStudio.VelocityRanger`.

| Message starts with | Meaning |
|---|---|
| `Warning:` | Fewer than 5 velocities entered |
| `Error:` | Invalid input, or copying failed |
| `Exception:` | Unexpected error or uncaught Objective-C exception |

Log messages can include text you typed. Swift crashes are not logged this way; see **Crash Reports** in Console.

## 8. Assumptions and limits

- Past and future iterations are independent and come from the same stable process.
- Velocities are roughly normally distributed.
- A change in team, sprint length or estimating scale, or a clear trend, can make the range misleading.
- Use it as a planning aid, not a commitment.

## 9. Statistical Rigor, Without the Complexity

Behind its simple interface is a statistical approach designed to account for variability in historical velocity and uncertainty in future average performance.

The 95% prediction interval provides a range for the average velocity over the planned iterations, rather than simply describing the variation observed in past sprints.

Results are rounded outwards to whole numbers, making them easier to interpret and apply during planning discussions.

## 10. Designed for Agile Practitioners

Whether you're a Scrum Master, Engineering Manager, Technical Program Manager, Product Owner, or an Agile team member, Velocity Ranger provides a practical way to bring statistical thinking into everyday delivery planning.

No complicated spreadsheets. No elaborate configuration. Just historical velocity, planned iterations, and a meaningful forecast.

## 11. Error messages

For incorrect velocity value:

![velocityranger-05](https://raw.githubusercontent.com/barshasantak/velocityranger/main/images/velocityranger-05.png)

<br>

For incorrect iterations value:

![velocityranger-06](https://raw.githubusercontent.com/barshasantak/velocityranger/main/images/velocityranger-06.png)

<br>

## 12. Reporting Issues
You can report any issues here: [https://forms.gle/XDUkjJ2TJzEruakX9](https://forms.gle/XDUkjJ2TJzEruakX9){:target="_blank"}

Please provide clear, detailed information and the correct repository for the issue so it can be properly triaged and addressed. 

<br>

**Velocity Ranger -** 
Turn past velocity into a clearer picture of what's ahead.

 <br>
 
 <hr>
 
 <small>*© 2026 Santak Das, Tara Design Studio. All rights reserved.*</small>

 <br>
