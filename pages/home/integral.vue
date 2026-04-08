<template>
	<view class="">
		<view class="top">
			<u-navbar :is-back="true" title="钻石商城" :background="background" :border-bottom="false"
				back-icon-color="#000" title-color="#000" :title-bold="true">
				<view class="u-slot-right">
					钻石规则
				</view>
			</u-navbar>
			<view class="my_box">
				<view class="name">我的积分</view>
				<view class="num">2209</view>
			</view>
		</view>
		<view class="bottom">
			<view class="tab_list">
				<view class="flex align-center">
					<view class="le" :class="title_act==0?'le ac':'le'" @click="change(0)">藏品
						<view class="line" v-if="title_act == 0"></view>
					</view>
					<view class="le" :class="title_act==1?'le ac':'le'" @click="change(1)">实物<view class="line"
							v-if="title_act == 1"></view>
					</view>

				</view>
			</view>
			<view class="nav_list">
				<view class="nav_box u-flex" v-if="title_act==0">
					<view @click="nav_act=index" :class="nav_act == index?'lists lists_act':'lists'"
						v-for="(item,index) in nav_list1" :key="index">{{item}}</view>
				</view>
				<view class="nav_box u-flex" v-if="title_act==1">
					<view @click="nav_act=index" :class="nav_act == index?'lists lists_act':'lists'"
						v-for="(item,index) in nav_list2" :key="index">{{item}}</view>
				</view>
			</view>
			<view class="content">
				<scroll-view scroll-y="true" class="scroll-Y" @scrolltolower="over">
					<view class="list_box">
						<view class="list" v-for="(item,index) in 8" :key="index" @click="util.urlTo('integral_info?id=47')">
							<view class="img_box">
								<image src="../../static/logo3.jpg" mode=""></image>
								<!-- <view class="num">
									剩余 <text class="bold">1760</text>
								</view> -->
							</view>
							<view class="text_box">
								<view class="title">爱神的箭卡所多所所所所所</view>
								<view class="flex align-center" style="font-size: 20rpx;margin-top: 20rpx;">
									<view class="left flex justify-center align-center">
										限量
									</view>
									<view class="right flex justify-center align-center  ">
										555份
									</view>
								</view>
								<view class="price">99积分</view>
							</view>
						</view>
					</view>
				</scroll-view>

			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				background: {
					backgroundColor: 'transparent',
				},
				title_act: 0,
				nav_act: 0,
				nav_list1: ['全部', '藏品', '盲盒'],
				nav_list2: ['全部', '手办', '家电', '卡券', '白酒'],

			}
		},
		methods: {
			change(num) {
				this.nav_act = 0
				this.title_act = num

			}

		}
	}
</script>

<style lang="scss">
	.top {
		background: url('@/static/new/integral_bg.png') no-repeat center;
		background-size: 100% 100%;
		min-height: 500rpx;


		.u-slot-right {
			position: absolute;
			right: 24rpx;
			color: #000;
			font-weight: bold;
		}

		.my_box {
			background: url('@/static/new/integral_bg2.png') no-repeat center;
			background-size: 100% 100%;
			width: 727rpx;
			height: 262rpx;
			border-top-left-radius: 30rpx;
			border-top-right-radius: 30rpx;
			padding: 77rpx 27rpx 0 67rpx;
			box-sizing: border-box;

			.name {
				color: #fff;
				font-size: 32rpx;
				font-weight: bold;
			}

			.num {
				margin-top: 40rpx;
				color: #fff;
				font-size: 32rpx;
				font-weight: bold;
			}
		}

	}

	.bottom {
		background: #fff;
		border-top-left-radius: 20px;
		border-top-right-radius: 20px;
		position: relative;
		bottom: 150rpx;

		.content {
			padding: 28rpx 30rpx 40rpx;
			background: rgb(250, 250, 250);
			margin-top: 30rpx;
			min-height: 55vh;

			.list_box {
				display: flex;
				align-items: center;
				justify-content: space-between;
				flex-wrap: wrap;

				.list {
					border-radius: 30rpx;
					background-color: #fff;
					margin-bottom: 27rpx;
					width: 330rpx;
					border: 1rpx solid #F5F5F5;

					.img_box {
						width: 100%;
						height: 330rpx;
						border-radius: 30rpx 30rpx 0 0;
						position: relative;

						image {
							width: 100%;
							height: 100%;
							position: relative;
							border-radius: 30rpx 30rpx 0 0;
						}

						.num {
							background: url('@/static/new/img_num.png') no-repeat center;
							background-size: 100% 100%;
							position: absolute;
							left: 25rpx;
							bottom: 0;
							width: 280rpx;
							height: 62rpx;
							line-height: 72rpx;
							text-align: center;
							font-size: 26rpx;
							color: #000;

							.bold {
								font-size: 36rpx;
								font-weight: bold;
							}
						}
					}

					.text_box {
						padding: 30rpx 20rpx;

						.title {
							font-size: 32rpx;
							line-height: 32rpx;
							color: #000;
							width: 100%;
							text-overflow: ellipsis;
							white-space: nowrap;
							overflow: hidden;
							font-weight: bold;
						}

						.left {
							display: inline-block;
							margin-top: 23rpx;
							padding: 0 8rpx;
							height: 36rpx;
							font-style: normal;
							font-weight: 700;
							font-size: 24rpx;
							line-height: 36rpx;
							color: #441c02;
							background: linear-gradient(23.86deg, #ffccb8 -15.3%, #ffc582 96.5%);
						}

						.right {
							display: inline-block;
							margin-top: 23rpx;
							padding: 0 8rpx;
							height: 36rpx;
							font-style: normal;
							font-weight: 700;
							font-size: 24rpx;
							line-height: 36rpx;
							color: #b47528;
							background: rgba(240, 213, 182, .24);
						}

						.price {
							margin-top: 20rpx;
							text-align: right;
							color: #000;
							font-size: 28rpx;
							font-weight: bold;
						}
					}
				}
			}
		}

		.tab_list {
			padding: 40rpx 0 30rpx 30rpx;



			.le {
				font-size: 36rpx;
				color: #9F9F9F;
				font-weight: 400;
				height: 80rpx;
				margin-right: 30rpx;
			}

			.ac {
				color: #282828;
				font-weight: 600;
			}

			.line {
				height: 8rpx;
				width: 80rpx;
				border-radius: 10rpx;
				background-color: #42D0EC;
				margin: 20rpx auto;
			}
		}

		.nav_list {

			padding-left: 30rpx;

			.lists {
				margin-right: 20rpx;
				width: 100rpx;
				height: 56rpx;
				line-height: 56rpx;
				text-align: center;
				background: #f5f5f5;
				border-radius: 59rpx;
				font-family: HarmonyOS Sans Regular;
				font-style: normal;
				font-weight: 400;
				font-size: 26rpx;
				color: rgba(0, 0, 0, .5);
			}

			.lists_act {
				background: #00cbd7;
				color: #fff;
			}

		}
	}
</style>
