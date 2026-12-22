# Learning Adaptive Prompting Policies for Cross-Dataset Cell Instance Segmentation

Nauman Riaz, WACV 2027, Oral Session 3A

The times are rehearsal targets. Advance manually at each new cue. Only the plain text is spoken.

## 1. Learning adaptive prompting policies

**0:00–0:12**  *Introduce yourself, then look at the cells on the right.*

Hi, I’m Nauman Riaz from DFKI and RPTU. We asked whether a model can learn to prompt a frozen segmenter on unfamiliar microscopy images.

## 2. Where would you point?

**0:12–0:22**  *Give the audience a moment to find a gap.*

Imagine you want a separate mask for every cell. The colored cells already have one. Where would you point next?

**0:22–0:34**  *Reveal the points on the unmarked cells.*

You’d probably click on a cell the model missed. But doing that by hand across thousands of images gets expensive. Can we teach a model that judgment?

## 3. How Qwen3-VL prompts SAM 3

**0:34–0:46**  *Point out the two overlapping boxes on the right of the image.*

We use Qwen3-VL as the policy. Here it starts with the word “cell” and two positive boxes that show SAM 3 what to look for.

**0:46–0:55**  *Show the first set of masks.*

SAM 3 draws the masks. We keep its weights fixed. In this example, 154 masks pass our acceptance checks.

**0:55–1:08**  *Show the policy’s actual point coordinates.*

Qwen sees the original image, this overlay and the remaining budget. Look at the gaps near the center. It places 34 points in a single action.

**1:08–1:17**  *Reveal only the masks that the system accepted.*

Some prompts fail to produce a useful mask. We keep 23 new masks alongside the first 154.

**1:17–1:25**  *Show the final action.*

That brings us to 177. The policy stops here, with two actions still available.

## 4. The policy adapts to each field

**1:25–1:35**  *Compare the sparse left image with the dense right image.*

Now compare that with a much sparser field. The same policy chooses just four points on the left.

**1:35–1:44**  *Reveal new masks in peach.*

Three of those points add masks. How much work the policy does depends on what the first pass missed.

## 5. How masks become demonstrations

**1:44–1:58**  *Explain why annotated masks alone do not tell us what to click.*

Where do the training examples come from? We have annotated cells, but nobody recorded the clicks. So we build an oracle that can see the annotations and test prompts with SAM 3.

**1:58–2:13**  *Show the five points and their effect in the yeast image.*

In this yeast image, the oracle finds five useful points and takes the prediction from 68 masks to 73. We save the observations and actions. The policy never sees the ground truth.

## 6. Imitation and reward-based learning

**2:13–2:24**  *Name the first stage, SFT.*

First, we fine-tune Qwen to imitate the oracle using over 23,000 decisions. That gives the policy a starting point.

**2:24–2:44**  *Explain the reward in terms of individual cells.*

Then we use GRPO. The policy tries eight prompt sequences on the same image. We favor sequences with higher rewards within that group. Points earn a reward for improving cell matches, and each point costs a little. Only the Qwen adapters change.

## 7. A held-out test on LIVECell

**2:44–3:02**  *Move from the varied source examples to the target image.*

Cells can look very different under another microscope. We train and select the policy on ten source datasets, then test it on 1,512 phase-contrast images from LIVECell. We never use LIVECell for training or checkpoint selection.

## 8. Instance segmentation on LIVECell

**3:02–3:13**  *Start with the three source-trained baselines.*

We match individual cells at an IoU threshold of point five. CellSAM leads the baselines with an AP of point three zero.

**3:13–3:20**  *Add the supervised policy.*

Imitating the oracle alone brings us to point three nine.

**3:20–3:30**  *Reveal the additional gain from GRPO.*

With GRPO, we reach point four seven seven. Both policies use exactly the same frozen SAM 3.

## 9. What changes after GRPO?

**3:30–3:39**  *Use the stricter AP threshold to explain the gain.*

At the stricter overlap threshold, AP rises from point two zero to point three two. F1 improves too.

**3:39–3:50**  *Acknowledge the trade-off.*

Foreground Dice drops slightly. The gains are in separating individual cells. The policy can add a mask, but it can’t undo a merge.

## 10. Learning to prompt a frozen segmenter

**3:50–4:00**  *Finish here. The next slide requires Q for questions.*

So, on LIVECell, learning where to point improved cell segmentation while SAM 3 stayed frozen. Thank you.
