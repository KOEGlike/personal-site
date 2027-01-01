<script lang="ts">
	import { projects } from '$lib/content/projects';
</script>

Hi there, I'm Marcell! <br /> I'm excited about embedded systems and designing PCBs! <br /> <br />
Here are some of my projects:

<ul>
	{#each projects as project}
		<li>
			<b>
				<a href={project.repo} target="_blank" rel="noopener noreferrer">
					{project.name}
				</a>
			</b>: {project.description}.
			{#if project.demo}
				Check out the <a href={project.demo} target="_blank" rel="noopener noreferrer"> demo </a>
			{/if}
		</li>
	{/each}
</ul>

<br />

Check out my
<a href="https://github.com/koeglike" target="_blank" rel="noopener noreferrer">GitHub</a>
and
<a href="https://www.linkedin.com/in/marcell-balazs123/" target="_blank" rel="noopener noreferrer">
	LinkedIn
</a>

<br />

I also keep a [journal](https://journal.koeg.dev) which you should totally check out!

<br />

My email is: <a href="mailto:me@koeg.dev">me@koeg.dev</a>
