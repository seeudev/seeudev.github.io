---
layout: layout.njk
title: Video Portfolio | seeudev
---

<div class="content-container">
<h2>Video Portfolio</h2>

A collection of previous video projects showcasing editing, motion graphics, and visual storytelling.

{% set videos = collections.video | reverse %} {# Get all items tagged 'video', reverse sort by date #}

{% if videos.length > 0 %}
    <div class="video-list">
    {% for video in videos %}
        <article class="video-preview">
            <div class="video-preview-embed">
                {% if video.data.videoUrl %}
                    {% if video.data.videoUrl.includes('youtube.com') or video.data.videoUrl.includes('youtu.be') %}
                        {# Extract YouTube video ID and create embed #}
                        {% set videoId = video.data.videoUrl.split('v=')[1] or video.data.videoUrl.split('youtu.be/')[1] %}
                        {% if videoId %}
                            {% set videoId = videoId.split('&')[0] %}
                            <iframe 
                                src="https://www.youtube.com/embed/{{ videoId }}" 
                                frameborder="0" 
                                allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                                allowfullscreen>
                            </iframe>
                        {% endif %}
                    {% elif video.data.videoUrl.includes('vimeo.com') %}
                        {# Extract Vimeo video ID and create embed #}
                        {% set videoId = video.data.videoUrl.split('vimeo.com/')[1] %}
                        {% if videoId %}
                            <iframe 
                                src="https://player.vimeo.com/video/{{ videoId }}" 
                                frameborder="0" 
                                allow="autoplay; fullscreen; picture-in-picture" 
                                allowfullscreen>
                            </iframe>
                        {% endif %}
                    {% else %}
                        {# Direct video file #}
                        <video controls>
                            <source src="{{ video.data.videoUrl }}" type="video/mp4">
                            Your browser does not support the video tag.
                        </video>
                    {% endif %}
                {% endif %}
            </div>
            <div class="video-preview-content">
                <h3>{{ video.data.title }}</h3>
                {% if video.data.videoType %}
                <p class="video-type">{{ video.data.videoType }}</p>
                {% endif %}
                {% if video.data.summary %}
                <p>{{ video.data.summary }}</p>
                {% endif %}
            </div>
        </article>
    {% endfor %}
    </div>
{% else %}
    <p>No videos found yet.</p>
{% endif %}
</div>
