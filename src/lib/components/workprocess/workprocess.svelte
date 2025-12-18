<script lang="ts">
	import type { AccordionData } from '../accordion/accordion.svelte';
	import Accordion from '../accordion/accordion.svelte';
	import Title from '../title/title.svelte';
	const description = 'Step-by-Step Guide to Achieving Your Business Goals';

	const accordion: AccordionData[] = [
		{
			title: 'Consultation',
			content:
				'During the initial consultation, we will discuss your business goals and objectives, target audience, and current marketing efforts. This will allow us to understand your needs and tailor our services to best fit your requirements.'
		},
		{
			title: 'Research and Stategi Development',
			content:
				'During the initial consultation, we will discuss your business goals and objectives, target audience, and current marketing efforts. This will allow us to understand your needs and tailor our services to best fit your requirements.'
		},
		{
			title: 'Implementation',
			content:
				'During the initial consultation, we will discuss your business goals and objectives, target audience, and current marketing efforts. This will allow us to understand your needs and tailor our services to best fit ,your requirements.'
		},
		{
			title: 'Monitoring and Optimization',
			content:
				'During the initial consultation, we will discuss your business goals and objectives, target audience, and current marketing efforts. This will allow us to understand your needs and tailor our services to best fit ,your requirements.'
		},
		{
			title: 'Reporting and Comunication',
			content:
				'During the initial consultation, we will discuss your business goals and objectives, target audience, and current marketing efforts. This will allow us to understand your needs and tailor our services to best fit ,your requirements.'
		},
		{
			title: 'Continual Improvement ',
			content:
				'During the initial consultation, we will discuss your business goals and objectives, target audience, and current marketing efforts. This will allow us to understand your needs and tailor our services to best fit ,your requirements.'
		}
	];
</script>

<section id="workprocess">
	<Title title="Our Working Process" {description} />
	<div class="mt-10">
		<Accordion data={accordion} />
	</div>
</section>
