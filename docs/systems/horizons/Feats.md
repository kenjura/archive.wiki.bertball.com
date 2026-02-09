




<script src="https://cdnjs.cloudflare.com/ajax/libs/lodash.js/4.17.21/lodash.min.js" integrity="sha512-WFN04846sdKMIP5LKNphMaWzU7YpMyCU245etK3g/2ARYbPK9Ub18eG+ljU96qKRCWh+quCY7yefSmlkQw1ANQ==" crossorigin="anonymous" referrerpolicy="no-referrer">
	
</script>


<script>
window.addEventListener('DOMContentLoaded', async () => {
	const response = await fetch('feats.json');
	const json = await response.json();

	// render();
	const target = document.createElement('div');
	target.setAttribute('id','target');
	document.getElementById('articleContent').appendChild(target);
	target.innerHTML = renderGrouped(json);
});
function renderGrouped(feats) {
	const superschools = [...new Set(feats.map(feat => feat.Superschool))];
	const schools = [...new Set(feats.map(feat => feat.School))];
	const types = [...new Set(feats.map(feat => feat.Type))];
	const levels = [...new Set(feats.map(feat => feat.Level))];

	return superschools.map(superschool => `<section class="sectionOuter">
		<h1>${superschool}</h1>
		<section class="section">			
			${schools
			.filter(school => feats.filter(feat => feat.School === school && feat.Superschool === superschool).length >= 1)
			.map(school => `<section>
				<h2>${school}</h2>
				${levels
				.filter(level => feats.filter(feat => feat.Level === level && feat.School === school && feat.Superschool === superschool).length >= 1)
				.map(level => `<section>
					<h3>Level ${level}</h3>
					<ul>
						${feats.filter(feat =>
							feat.Superschool === superschool &&
							feat.School === school &&
							feat.Level === level).map(feat => `<li>
							<a href="#">${feat.Name}</a>: ${feat.Description}
						</li>`).join('\n')}
					</ul>
				</section>`).join('\n')}
			</section>`).join('\n')}
		</section>
	</section>`).join('\n');

	// return groupedFeats;
}

</script>