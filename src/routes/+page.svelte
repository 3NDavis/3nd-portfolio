<script lang="ts">
// @ts-nocheck
    import doc from '#lib/assets/document-orange-circle.svg'
    
    import Socials from '#lib/components/socials.svelte';
    import Highlight from '#lib/components/highlight-bento.svelte';
    import About from "./about.md"
    
    import { Tooltip, Popover } from "flowbite-svelte";
    const projects = [
        //https://studio-forecast.itch.io/right-as-rain
        { alt: "Right As Rain", src: "/app-icons/right-as-rain.png", slug:"/projects/Right-As-Rain", popoverTitle: "Right As Rain", popoverContent:"A Weather Themed PVP Bullethell" },
        { alt: "Shooting Star", src: "/app-icons/shooting-star.png", slug:"/projects/Shooting-Stars", popoverTitle: "Shooting Stars", popoverContent:"A cozy puzzle game about repairing constellations" },
        { alt: "Grid Combat Tetris", src: "/app-icons/synthset.png", slug:"https://3ndavis.itch.io/grid-combat-tetris", popoverTitle: "Grid Combat Tetris", popoverContent:"Grid based combat that creates the pieces for a tetris board" },
    ];
        const tools = [
        { alt: "Shared Values", src: "/app-icons/shared-value.png", slug:"/tools/Shared-Values", popoverTitle: "Shared Values", popoverContent:"A unity inspector dependency injection framework" },
        { alt: "SO Controller", src: "/app-icons/so-controller.png", slug:"/tools/SO-Character-Controller", popoverTitle: "Scriptable Object Character Controller", popoverContent:"A codeless reprogrammable character controller" },
        { alt: "Perspective", src: "/app-icons/perspective.png", slug:"/tools/Perspective-Tool", popoverTitle: "Perspective Builder", popoverContent:"Move an object while retaining an object's position relative to a perspective" },
    ];

    let { data } = $props();
</script>

<style>

/* Extra small devices (phones, 600px and down) */
@media only screen and (max-width: 800px) {
    h2{
        font-size: 4vw;
        font-weight: bold;
    }
    .topPadding{
        padding-top: 10vw;
    }
    .mobileWidth{
        width: 100%;
    }
    .mobileGrid{
        display: block;
    }
    .highlightGrid{
        /* mx-[.5vw] my-[1vw] mobileGrid grid-rows-2 gap-y-5 */
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
    .highlightH{
        height: 20vw;
    }
    .bottom{
        height: 80px;
    }
}
@media only screen and (min-width: 800px){
    h2{
        font-size: 1.5vw;
        font-weight: bold;
    }
    .topPadding{
        padding-top: 3vw;
    }
    .mobileWidth{
        width: 100%;
    }
    .mobileGrid{
        display: grid;
    }
    .highlightGrid{
        grid-template-rows: repeat(2, minmax(0, 1fr));
    }
    .highlightH{
        height: 11vw;
    }
    .bottom{
        height: 3vw;
    }
}
</style>

<div-center class="topPadding">
    <full-bento>
        <div class="mobileGrid grid-cols-4">
            <!-- Left Pillar -->
            <div class="col-start-1 col-span-3">
                <!-- top -->
                <div class="row-span-5 mobileGrid grid-cols-5">
                    <!-- about -->
                    <div class="col-span-3 padded mobileWidth full">
                        <bento-box class="full">
                            <div class="mr-[4vw] mb-15">
                                <h2>Hi, I'm Ethan Davis.</h2>
                                <About/>
                            </div>
                            <div class="absolute w-[96%] bottom-[.5vw]">
                                <Socials/>
                            </div>
                        </bento-box>
                    </div>
                    <!-- highlight -->
                    <div class="col-span-2 padded mobileWidth">
                        <bento-box class="h-full">
                            <bento-label>Highlights</bento-label>
                            <div class="mx-[.5vw] my-[1vw] grid highlightGrid gap-y-5">
                                {#each data.highlights as highlight, i}
                                    <div class="highlightH">
                                        <Highlight {highlight}/>
                                    </div>
                                {/each}
                            </div>
                        </bento-box>
                    </div>
                </div>
                <!-- bottom -->
                <div class="row-span-2 mobileGrid grid-cols-2">
                    <!-- projects -->
                    <div class="padded mobileWidth">
                        <bento-box class="full">
                            <a href="/projects" class="orange">
                                <bento-label>Games I Made</bento-label>
                            </a>
                            <div class="content-center">
                                <div class="grid grid-cols-3 gap-[1.5vw] mx-[1vw] content-center">
                                    {#each projects as project}
                                    <a href="{project.slug}">
                                        <img class="growhover w-full" src={project.src} alt={project.alt} />
                                        <Popover class="popover text-[.6vw]" title={project.popoverTitle}>{project.popoverContent}</Popover>
                                    </a>
                                    {/each}
                                </div>
                            </div>
                        </bento-box>
                    </div>
                    <!-- tools -->
                    <div class="padded mobileWidth">
                        <bento-box class="full">
                            <a href="/tools" class="orange">
                                <bento-label>Tools I Made</bento-label>
                            </a>
                            <div class="p-[5%] content-center">
                                <div class="grid grid-cols-3 gap-[1.5vw] mx-[1vw] place-content-center">
                                    {#each tools as item}
                                        <a href="{item.slug}">
                                            <img class="growhover" src={item.src} alt={item.alt} />
                                            <Popover class="popover text-[.6vw]" title={item.popoverTitle}>{item.popoverContent}</Popover>
                                        </a>
                                    {/each}
                                </div>
                            </div>
                        </bento-box>
                    </div>
                </div>
            </div>
            <!-- Right Pillar -->
            <div class="col-start-4 mobileGrid grid-rows-6 mobileWidth">
            <!-- skills -->
                <div class="row-span-5 padded mobileWidth">
                    <bento-box class="full">
                        <bento-label>Skills</bento-label>
                        <div class="px-[.3vw]">
                            {#each data.skills as {title, skills}}
                                <div class="mt-[1vw]]">
                                    <h4 class="static text-[1.2vw] pb-[1vw]">{title}</h4>
                                        <div class="grid grid-cols-3 gap-[.5vw]">
                                            {#each skills as skill}
                                                <skill-label>{skill}</skill-label>
                                            {/each}
                                    </div>
                                    <hr class="skill-divider" />
                                </div>
                            {/each}
                        </div>
                        <!-- <h4 class="text-[1.2vw] text-center">Resumé</h4>
                        <div class="grid grid-rows-1 justify-center">
                            <div  class="w-[3.5vw]">
                                <a href="/resume">
                                    <Tooltip class="tooltip" arrow={false}>Resumé</Tooltip>
                                    <img class="growhover" alt="Resumé" src={doc} />
                                </a>
                            </div>
                        </div> -->
                    </bento-box>
                </div>
            <!-- languages -->
                <div class ="padded mobileWidth">
                    <bento-box class="full">
                        <bento-label>Languages</bento-label>
                        <div class="px-[.3vw] mt-1 mb-1 grid grid-cols-3 gap-[.5vw]">
                            {#each data.languages as {language}}
                                <skill-label>{language}</skill-label>
                            {/each}
                        </div>
                    </bento-box>
                </div>
            </div>
        </div>
        <div class="bottom"></div>
    </full-bento>
</div-center>