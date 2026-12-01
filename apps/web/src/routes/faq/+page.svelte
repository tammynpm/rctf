<script lang="ts">
  import Markdown from '$lib/components/markdown.svelte'
  import Card from '$lib/ui/card.svelte'

  const faq = `
## How can I participate in this competition?
The competition runs from December 4th to December 6th. **Scoring/challenges are remote/online, so you don't have to be in person to compete.** To access challenges and submit flags, you must [register an account](https://minuteman.umasscybersec.org/register) with your Five College email (@umass.edu, @amherst.edu, @smith.edu, @hampshire.edu, or @mtholyoke.edu) and make a team (even if it's just yourself).

## What are the prizes in UMassCTF?
You can find all of our prizes in <#1293735493376147486> .

## I have a question about a specific challenge, who should I ask?
If you have specific questions, you can react to the ticket message in <#1293718361825345567> , and an organizer will be with you shortly.

## What are the allowed team sizes?
The allowed team size is maximum 4 and minimum 1 (solo).

## How do I swap teams?
Please make a ticket in <#1293718361825345567> or contact an organizer to swap teams.

## I don't have a team; can I still participate?
You absolutely can! If you are looking for members (**optional; you can participate as a team of one/solo**), you can message people in <#1293714157652279398>.

## Am I allowed to post challenge write ups?
We encourage players to publish write ups for our challenges (see <#1293735493376147486>), however please wait until the competition has ended before sharing these with people other than your team. 

## When does registration open?
Before the competition. You can pre-register at https://minuteman.umasscybersec.org/register.

## I have a question that is not listed here, how can I get help?
To receive help with a question that is not listed above or in <#1293714255568441394> , you can either ask in the <#1293723875456323584>, or open a ticket in <#1293718361825345567> .

## What is the flag format?
\`MINUTEMAN{test_flag}\`
`
</script>

<faq-page>
  <Card title="FAQ">
    <Markdown content={faq} />
  </Card>
</faq-page>

<style>
  faq-page {
    display: flex;
    flex-direction: column;
    gap: var(--space-s);
    inline-size: 100%;
    max-inline-size: calc(var(--measure) + 2rem);
    margin-inline: auto;
    padding-inline: 1rem;

    @media (width >= 48rem) {
      max-inline-size: calc(var(--measure) + 4.5rem);
      padding-inline: 2.25rem;
    }
  }
</style>