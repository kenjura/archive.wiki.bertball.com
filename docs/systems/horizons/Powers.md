<!-- DYNAMIC PAGE -->

<style>
.class-selector {
	border: 1px solid var(--color2); 
	border-radius: 3px;
	padding: 20px;
	color: var(--color2);
	display: inline-block;
	margin-right: 20px;
	cursor: pointer;
}
.class-selector:hover {
}
</style>
<div>
	<div class="class-selector" onclick="changeClass('Invocation')" style="color: var(--color2); border-color: var(--color2);">Invocation</div>
	<div class="class-selector" onclick="changeClass('Thaumaturgy')" style="color: var(--color3); border-color: var(--color3);">Thaumaturgy</div>
	<div class="class-selector" onclick="changeClass('Elementalism')" style="color: var(--color4); border-color: var(--color4);">Elementalism</div>
	<div class="class-selector" onclick="changeClass('Psionics?')" style="color: var(--color5); border-color: var(--color5);">Psionics</div>

</div>





<script src="https://cdnjs.cloudflare.com/ajax/libs/lodash.js/4.17.21/lodash.min.js" integrity="sha512-WFN04846sdKMIP5LKNphMaWzU7YpMyCU245etK3g/2ARYbPK9Ub18eG+ljU96qKRCWh+quCY7yefSmlkQw1ANQ==" crossorigin="anonymous" referrerpolicy="no-referrer">
	
</script>


<script>
	window.currentClass = 'Invocation';
	window.rawPowers = [];
window.addEventListener('DOMContentLoaded', async () => {
	// render();

	const response = await fetch('powers.json');
	const json = await response.json();
	window.rawPowers = json;

	const target = document.createElement('div');
	target.setAttribute('id','target');
	document.getElementById('articleContent').appendChild(target);
	target.innerHTML = renderGrouped(json);
});
// document.getElementById('filter').addEventListener('keyup',(e) => {
// 	window.filterStr = document.getElementById('filter').value;
// });
function changeClass(newClass) {
	window.currentClass = newClass;
	document.getElementById('target').innerHTML = renderGrouped(window.rawPowers);
}
function renderGrouped(powers) {
	const classPowers = powers.filter(power => power.Class === window.currentClass);
	const schools = [...new Set(classPowers.map(power => power.School))];
	const spheres = [...new Set(classPowers.map(power => power.Sphere))];
	const classifications = [...new Set(classPowers.map(power => power.Classification))];
	const ranks = [0,1,2,3,4,5];

	return schools.map(school => `<section class="sectionOuter">
		<h1>${school}</h1>
		<section class="section">			
			${spheres
			.filter(sphere => powers.filter(power => power.Sphere === sphere && power.School === school).length >= 1)
			.map(sphere => `<section>
				<h2>${sphere}</h2>
				${ranks
				.filter(rank => powers.filter(power => power['Min Rank'] === rank && power.Sphere === sphere && power.School === school).length >= 1)
				.map(rank => `<section>
					<h3>Rank ${rank}</h3>
					<ul>
						${powers.filter(power =>
							power.School === school &&
							power.Sphere === sphere &&
							power['Min Rank'] === rank).map(power => `<li>
							<a href="#">${power.Name}</a>: ${power.Description}
						</li>`).join('\n')}
					</ul>
				</section>`).join('\n')}
			</section>`).join('\n')}
		}</section>
	</section>`).join('\n');

	// return groupedPowers;
}


// function renderGrouped() {
// 	const { powers } = window;
// 	// const groupedPowers = _.groupBy(powers, power => [power.Class, power.School, power.Sphere, power['Min Rank']]);
// 	// console.log({groupedPowers});
// 	const classes = [...new Set(powers.map(power => power.Class))];
// 	const schools = [...new Set(powers.map(power => power.School))];
// 	const spheres = [...new Set(powers.map(power => power.Sphere))];
// 	const classifications = [...new Set(powers.map(power => power.Classification))];
// 	const ranks = [0,1,2,3,4,5];

// 	return classes.map(clas => `<section class="sectionOuter">
// 		<h1>${clas}</h1>
// 		<section class="section">${
// 			schools
// 			.filter(school => powers.filter(power => power.School === school && power.Class === clas).length >= 1)
// 			.map(school => `<section>
// 				<h2>${school} school</h2>
// 				${spheres
// 				.filter(sphere => powers.filter(power => power.Sphere === sphere && power.School === school && power.Class === clas).length >= 1)
// 				.map(sphere => `<section>
// 					<h3>${sphere} sphere</h3>
// 					${ranks
// 					.filter(rank => powers.filter(power => power['Min Rank'] === rank && power.Sphere === sphere && power.School === school && power.Class === clas).length >= 1)
// 					.map(rank => `<section>
// 						<h4>Rank ${rank}</h4>
// 						<ul>
// 							${powers.filter(power =>
// 								power.Class === clas &&
// 								power.School === school &&
// 								power.Sphere === sphere &&
// 								power['Min Rank'] === rank).map(power => `<li>
// 								<a href="#">${power.Name}</a>: ${power.Description}
// 							</li>`).join('\n')}
// 						</ul>
// 					</section>`).join('\n')}
// 				</section>`).join('\n')}
// 			</section>`).join('\n')
// 		}</section>
// 	</section>`).join('\n');

// 	// return groupedPowers;
// }



// function render() {
// 	const { powers } = window;
// 	const filteredPowers = typeof(window.filterStr) === 'string' ? powers.filter(power => JSON.stringify(power).match(window.filterStr)) : powers;
// 	const powersHtml = `<table>
// 		<tr>
// 			<th>Name</th>
// 			<th>Class</th>
// 			<th>School</th>
// 			<th>Sphere</th>
// 			<th>Classification</th>
// 			<th>Min Rank</th>
// 			<th>Description</th>
// 		</tr>
// 		${filteredPowers.map(power => `<tr>
// 			<td>${power.Name}</td>
// 			<td>${power.Class}</td>
// 			<td>${power.School}</td>
// 			<td>${power.Sphere}</td>
// 			<td>${power.Classification}</td>
// 			<td>${power['Min Rank']}</td>
// 			<td>${power.Description}</td>
// 		</tr>`).join('\n')}
// 	</table>`;
// 	document.getElementById('powers-viewer').innerHTML = powersHtml;
// }
</script>