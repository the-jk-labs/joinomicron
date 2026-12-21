<script lang="ts">
  import { ArrowUpRight } from "@lucide/svelte";
  import type { GetImageResult } from "astro:assets";

  let { image }: { image: GetImageResult } = $props();
</script>

<section id="story" class="mx-auto max-w-[1200px] px-6 py-16 sm:px-10 sm:py-20 lg:py-28">
  <div class="flex flex-col gap-10 sm:gap-12 lg:grid lg:grid-cols-[minmax(0,5fr)_minmax(0,7fr)] lg:gap-x-16 lg:gap-y-0">
    <h2
      class="order-1 font-serif text-[34px] leading-[1.1] font-bold tracking-tight text-[#101418] sm:text-[42px] lg:col-start-1 lg:row-start-1 dark:text-[#f4f4ef]"
    >
      Our story
    </h2>

    <img
      src={image.src}
      srcset={image.srcset}
      sizes="(max-width: 1024px) 90vw, 360px"
      width={image.attributes.width}
      height={image.attributes.height}
      alt="Omicron writer rabbit illustration"
      class="order-3 w-full max-w-[360px] lg:order-none lg:col-start-1 lg:row-start-2 lg:mt-8"
    />

    <div
      class="order-2 space-y-5 text-[17px] leading-[1.65] text-[#3a4048] lg:order-none lg:col-start-2 lg:row-span-2 lg:row-start-1 dark:text-[#a9b2bd]"
    >
      <p>
        Omicron began with a simple observation: the web's best writing shouldn't be locked inside walled gardens. We
        believe publishing online should work more like email: open, interoperable, and owned by no one.
      </p>
      <p>
        Built on open federation protocols, Omicron lets writers publish from their own corner of the internet while
        reaching readers everywhere. Follow a blog from any compatible platform, reply across instances, and take your
        audience with you if you ever move, with no vendor lock-in.
      </p>
      <p>
        The software is free and open source, developed in the open and shaped by the community that runs it. We support
        the fediverse, freedom, and creators earning a living on their own terms. Ethical monetization (paid
        subscriptions, donations, honest sponsorships) is welcome here. What we don't support is the surveillance model:
        anti-privacy ads and monopolies that track and gatekeep the open web.
      </p>
      <p>
        We are still early, and deliberately so. Omicron grows instance by instance, writer by writer, guided by a
        simple principle: the platform belongs to the people who use it.
      </p>
      <div class="mt-8 flex items-center gap-2 border-t border-[#e8e4dc] pt-5 dark:border-white/10">
        <img
          src="/ose-icon-gradient.svg"
          alt=""
          width="80"
          height="80"
          class="size-14 shrink-0 sm:size-20 dark:hidden"
        />
        <img
          src="/ose-icon-white.svg"
          alt=""
          width="80"
          height="80"
          class="hidden size-14 shrink-0 sm:size-20 dark:block"
        />
        <div>
          <p class="text-[16px] text-balance">
            Omicron is a member of
            <a
              href="https://www.opensourceeurope.org/"
              class="font-semibold text-[#101418] underline-offset-4 hover:underline dark:text-[#f4f4ef]"
              >Open Source Europe</a
            >.
          </p>
          <a
            href="https://opencollective.com/omicron"
            class="mt-1 inline-flex items-center gap-1 text-[14px] font-medium text-[#5b4fc4] underline-offset-4 hover:underline sm:text-[15px] dark:text-[#ab92f0]"
          >
            Donate on Open Collective
            <ArrowUpRight class="size-4 shrink-0" aria-hidden="true" />
          </a>
        </div>
      </div>
    </div>
  </div>
</section>
