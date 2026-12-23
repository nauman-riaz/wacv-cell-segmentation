# Learning Adaptive Prompting Policies for Cross-Dataset Cell Instance Segmentation

Nauman Riaz, WACV 2027, Oral Session 3A

The times are rehearsal targets. Advance manually at each new cue. Only the plain text is spoken.

## 1. Learning adaptive prompting policies

**0:00–0:12**  *Start with a single click, then ask whether it can transfer.*

In microscopy, a single click can help a segmentation model find a cell it missed. Can we teach another model where to click, even on images it’s never seen before?

## 2. Where would you point?

**0:12–0:22**  *Give the audience time to look for an unmarked cell.*

Imagine you want a separate mask for every cell. The colored cells already have one. Where would you point next?

**0:22–0:32**  *Reveal the points on the unmarked cells.*

You’d probably click on a cell with no color. Now imagine doing that by hand across thousands of images. We want a model to make that decision for us.

## 3. How Qwen3-VL prompts SAM 3

**0:32–0:44**  *Point out the two overlapping boxes on the right.*

We use a vision-language model, Qwen3-VL, to choose the prompts. Here, it sends SAM 3 the word “cell” and the two overlapping boxes on the right.

**0:44–0:52**  *Show the first accepted masks.*

SAM 3 draws the masks. We keep its weights fixed. In this image, 154 masks pass our checks.

**0:52–1:04**  *Direct attention to the central gaps and the 34 points.*

Qwen sees the original image, the mask overlay, and how many actions it has left. Notice the gaps near the center. In a single action, it places 34 points.

**1:04–1:12**  *Follow the peach outlines around the new masks.*

The peach outlines show where SAM 3 added new masks. Those 34 points gave us 23 more masks.

**1:12–1:20**  *Explain why the action budget need not be exhausted.*

That brings the total to 177. The policy stops here, with two actions still available.

## 4. The policy adapts to each field

**1:20–1:30**  *Identify both examples as SFT, then compare the left and right fields.*

Both examples use our supervised policy. In the sparse field on the left, it chooses just four points instead of 34.

**1:30–1:37**  *Compare the outlined additions.*

Those four points add three masks. The number of clicks depends on what the first pass missed.

## 5. How the oracle teaches the policy where to point

**1:37–1:45**  *Pause on the dark cell in the center.*

So how do we teach the policy where to point? Look at the dark yeast cell in the center. SAM 3 missed it.

**1:45–1:56**  *Trace the dashed annotation, then indicate the orange point.*

The dashed line shows the annotated cell boundary. During training, a program we call the oracle uses that outline to place a point inside the cell.

**1:56–2:09**  *Explain how the recovered mask gives a training example.*

With that one point, SAM 3 recovers the cell. The score improves, so we keep the click as a training example. The policy learns to predict that point without seeing the annotation.

## 6. Imitation and reward-based learning

**2:09–2:18**  *Connect the previous oracle point to supervised fine-tuning.*

First comes supervised fine-tuning, or SFT. Qwen learns to imitate the oracle using over 23,000 decisions.

**2:18–2:24**  *Follow the branches from one training image to eight prompt sequences.*

Then we use GRPO. The policy tries eight prompt sequences on the same image.

**2:24–2:30**  *Reveal the total rewards. The equation applies to point actions.*

Better matches between masks and cells earn a reward, and each point has a small cost.

**2:30–2:35**  *Compare the sequences with the mean. Mint marks the four above it.*

We add up the rewards and favor sequences that score above the group average.

**2:35–2:40**  *Point out which parameters change and which stay frozen.*

Only Qwen’s adapters change. SAM 3 stays frozen.

## 7. A held-out test on LIVECell

**2:40–2:58**  *Move from the varied source examples to the held-out target.*

How well does this transfer to a new dataset? We train and select the policy on ten source datasets. Then we test it on 1,512 phase-contrast images from LIVECell. We never use LIVECell for training or model selection.

## 8. Instance segmentation on LIVECell

**2:58–3:10**  *Use the Cellpose definition of AP. Start with the three source-trained baselines.*

We use Cellpose-style AP. We match masks to cells one to one, at an IoU of at least 50 percent. CellSAM leads the baselines at 0.299.

**3:10–3:15**  *Add the supervised policy.*

Imitating the oracle alone brings us to 0.389.

**3:15–3:25**  *Emphasize the 8.85-point gain over supervised imitation.*

GRPO adds nearly nine AP50 points over imitation alone. Both policies use the same frozen SAM 3.

## 9. What changes after GRPO?

**3:25–3:34**  *Use the stricter overlap threshold to explain the gain.*

At 75 percent IoU, the score rises from 0.20 to 0.32. F1 improves too.

**3:34–3:45**  *Acknowledge the trade-off in foreground Dice.*

Foreground Dice drops slightly. We get better matches for individual cells, but the policy has a limit. It can add a mask. It can’t split a merged one.

## 10. Learning to prompt a frozen segmenter

**3:45–4:00**  *Pause on the closing contacts. Press Q only for discussion.*

Our results show that a model can learn where to point, transfer that skill to an unseen dataset, and improve cell segmentation without changing a single weight in SAM 3. Thank you.
